
The Mata Elang source code consists of several programming and scripting languages. The scripting language is used for automating build and docker containers for sensors.

For this reason, we standardized coding scheme for extensible development reasons:

- No more than a single statement per line, for bash scripting, there might be a pipelining (||) or chaining (&&), so it is separated by a backslash and the new line between statements.
- Comments must be added for understandable reasons in every statement context.
- Use of the information before including the coding script
- Naming variables are adjusted globally for easy understand by others
