# OS Command Injection — Apprentice Notes

## 1. What is OS command injection?

OS command injection occurs when an application passes untrusted input into an operating-system command in a way that lets the input alter the command's structure or execute additional commands.

For example, an application may call a system utility to check product availability, perform diagnostics, or process a filename. If user input is concatenated into a shell command without safe handling, shell syntax can change what the server executes.

## 2. Why it is serious

Commands execute with the privileges of the application process. Depending on those privileges and host configuration, command injection can lead to:

- Reading or modifying application-accessible files.
- Accessing environment variables or secrets.
- Changing application data or system state.
- Connecting to other systems.
- Further compromise of the host or environment.

## 3. Useful commands in a controlled lab

For basic identification, a lab may use harmless commands that reveal limited context, such as the current account identity or current working directory. The PortSwigger simple Apprentice lab uses `whoami` to demonstrate that a command supplied through the vulnerable parameter executes under the web application's operating-system account.

Do not run destructive commands, persistence commands, or commands that access data outside the lab objective.

## 4. How injection occurs

The vulnerable pattern is:

1. The application receives a user-controlled value.
2. It concatenates that value into a command string.
3. A shell interprets the complete string.
4. Shell metacharacters or syntax in the input change command execution.
5. Output or side effects are returned or become observable.

Command injection can be **in-band** (output appears in the response) or **blind** (the response does not show output; carefully controlled side effects or timing may be observable). The simple Apprentice lab is in-band.

## 5. Testing approach in an authorized lab

- Identify features likely to invoke system utilities, such as ping, stock checks, file conversion, or diagnostics.
- Capture the relevant HTTP request in Burp Suite.
- Identify input parameters that may be passed to the operating system.
- Establish a baseline response.
- Use a harmless proof-of-execution check only in the designated lab.
- Compare output and response behavior to the baseline.
- Document the exact parameter, evidence, and impact without executing unnecessary commands.

## 6. Apprentice lab concept

The stock-check request contains a store identifier that is included in an OS command. The lab demonstrates that a shell control character can separate the expected input from an additional harmless identity command. The response includes the command output, confirming that the input reaches a shell unsafely.

## 7. Prevention

- **Avoid shell commands when possible.** Use language APIs or libraries for the required operation.
- If a process must be launched, use an API that passes executable and arguments separately without invoking a shell.
- Validate values against strict allowlists and expected formats.
- Never assume escaping alone is a complete defense across shells and operating systems.
- Run the process with the minimum required privileges.
- Restrict filesystem, network, and environment access.
- Use timeouts, resource limits, and safe error handling.
- Log relevant security events without logging secrets.

## Lesson-by-lesson recap

| Learning item | What to remember |
|---|---|
| What is OS command injection? | Untrusted input changes an operating-system command executed by the application. |
| Useful commands | Harmless identity or environment queries can help confirm execution context in a controlled lab. |
| Injecting OS commands | Shell metacharacters can alter command structure when input is concatenated into a shell string. |
| Injecting OS commands — continued | Output may appear directly (in-band) or only through observable side effects (blind); use minimal, harmless proof-of-concept tests. |
| OS command injection, simple case lab | A stock-check parameter was used to demonstrate execution of a harmless identity command and reveal the process account. |

## 8. Apprentice learning-path inventory (5 items)

1. What is OS command injection?
2. Useful commands
3. Injecting OS commands
4. Injecting OS commands — continued
5. Lab: OS command injection, simple case

## 9. Completed lab report

- [Lab 1 — OS command injection, simple case](labs/lab-01-os-command-injection-simple-case.md)

## 10. Quick self-test

**Q: What is the root cause of OS command injection?**

A: Untrusted input is incorporated into an OS command in a way that allows the input to become command syntax.

**Q: Why is using an argument array safer than building a shell string?**

A: Arguments are passed as separate values to the process rather than being reinterpreted as shell syntax. Input validation and safe API use are still required.

**Q: What does `whoami` demonstrate in the lab?**

A: It shows which OS account is executing the injected command, helping establish the privileges of the vulnerable process.

## Key takeaway

Do not construct shell commands from user input. Prefer safe library functions, avoid invoking a shell, and apply least privilege to limit impact if an injection flaw exists.

## References

- [PortSwigger — OS command injection](https://portswigger.net/web-security/os-command-injection)
- [PortSwigger lab: OS command injection, simple case](https://portswigger.net/web-security/os-command-injection/lab-simple)
- [OWASP OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
