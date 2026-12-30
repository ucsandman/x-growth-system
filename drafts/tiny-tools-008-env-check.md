# env-check draft (tool 008, shipped Nov 2)

Post 1
I ship one tiny free micro-tool every Monday. Tool 008 is env-check: it finds the environment variables a codebase expects, shell $VAR and ${VAR}, Python os.environ and os.getenv, JavaScript process.env, and reports each as set or unset against the environment you are standing in.

Post 2
Every project with external services has a hidden setup step: the env vars it expects, scattered across scripts, app code, and deploy configs. The README usually says "set your env vars" and never says which ones.

Post 3
It shows defaults found in the code, so you can tell a variable with a sane fallback from one that will crash without a value, and lists every file that references each variable. The report never shows values, so it is safe to paste into a session note or a ticket.

Post 4
Eight tools in and the rules hold. Python 3.8+, no dependencies, read-only, MIT licensed, no accounts, no telemetry, no upsell. No .env parsing, no fixing: it reports what is missing and never writes a .env file or exports anything into your shell.

Post 5
Small boring tools that do one thing well beat one big clever tool. That was the whole bet.

https://github.com/ucsandman/tiny-tools
