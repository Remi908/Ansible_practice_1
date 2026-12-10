# Run two Ansible playbooks and email the failures

1. In `inventory.ini`, enter the real connection addresses or use your own inventory. In `request.yml`, list the requested inventory names and configure the STARTTLS mail relay, sender and recipients. If login is required, supply `smtp_username` and `smtp_password` through Ansible Vault or an AAP credential.
2. Extract the project, change into its directory and install the mail collection if needed.

   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

3. Run the request.

   ```bash
   ansible-playbook -i inventory.ini main.yml -e @request.yml
   ```

The two sample playbooks perform read-only checks on Linux SQL Server hosts. To adapt your playbooks, use the guarded task block and rescue shown in each example. Ordinary module errors enter rescue, which records the exact task and module result. After each remote operation, register its result and use the connection check from the example. This captures a lost connection at the step where it happened. The YAML anchor on the task name and its matching alias reuse the same name for reporting. If you need facts, run the setup module explicitly as a tracked task inside the block.

Each server keeps its own first failure in a fact for the remainder of the job. Later work on that server is skipped. The final play prints each outcome, sends one email from the controller for the whole request and fails the affected hosts. A successful request sends no email. For an unreachable host, the email and final failure message say UNREACHABLE. The recap counts that host as failed because the final task explicitly fails it.

Diagnostic logs contain the module's available message, return code, stdout and stderr, including failed loop results. Each field is limited to 3,000 characters. For a sensitive task, set `no_log: true` and set `redact_report: true` on its following connection-check import. For a sensitive play or block, set both on the play or block. Use non-sensitive task names. Errors intentionally ignored with ignore_errors or handled inside your own rescue follow your chosen task semantics. Allow a failure to reach the example's rescue if it should trigger an alert.

For AAP, select main.yml, provide the request variables as Extra Variables, and include community.general in the execution environment. Keep the job template at one job slice for a single report. The execution environment must be able to reach the SMTP relay. SMTP rejection fails the mail task and appears in job output. Invalid playbook syntax and jobs interrupted before the reporting play cannot send this report.
