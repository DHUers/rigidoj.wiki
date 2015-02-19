This is a enum type used to communicate between the web server and judger.

It's stored as a integer, but represented as a string.

- 0: `draft`, used by internal, to indicate the solution is a draft. (not use currently)
- 1: `judging`, the solution is in the rabbitmq queue and not yet being processed by the judger.
- 2: `network_error`, the judger may encounter some network issue or wired things, the judger can put the solution back to the queue any time.
- 3: `judge_error`, the judger broke. It may has wrong configuration and can't recover from the error state. OJ has to notify the admin to work it out.
- 4: `accept_answer`, the solution is correct.
- 5: `wrong_answer`, the solution is incorrect.
- 6: `time_limit_exceeded`, the solution exceed the time limit.
- 7: `memory_limit_exceeded`, the solution exceed the memory limit.
- 8: `presentation_error`, the solution is correct but its presentation doesn't match the required.
- 9: `runtime_error`, the solution segment fault during the execution.
- 10: `compile_error`, the solution can't be compiled.
- 11: `output_limit_exceeded`, the output length is exceeded than the maximum.