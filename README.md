# copied from 
https://towardsdatascience.com/how-to-easily-create-a-pdf-file-with-python-in-3-steps-a70faaf5bed5

# I copy and pasted!

# the biggest pain in the ass?
* getting the Windows path to play nice  with wkhtmltopdf

# TODO
* get a function to read a csv file and populate the form to create many PDFs
* each PDF then gets sent to an email

## Security reminders for contributors

Please follow these practices so this repository stays safe to share:

- **Never commit secrets.** API keys, tokens, passwords, private keys, certificates and service-account files do not belong in git.
- **Keep real values in a local `.env` file** that is listed in `.gitignore`. Commit only a `.env.example` with placeholder values.
- **Do not commit virtual environments or installed libraries** (`venv/`, `env/`, `node_modules/`). List dependencies in `requirements.txt` or `package.json` instead.
- **Check `.gitignore` before your first commit** so env files, keys, caches, logs and build output are never staged.
- **Treat any committed secret as compromised.** Revoke or rotate it at the provider straight away. Deleting it in a later commit does not remove it from git history.
- **Scan for secrets before you push.** Run a scanner such as Betterleaks or Gitleaks locally, or as a pre-commit hook or CI step.
- **Review what you are about to commit** with `git status` and `git diff --staged`.
- **Use separate, least-privilege keys** for development and production, and prefer environment variables or a secrets manager.
