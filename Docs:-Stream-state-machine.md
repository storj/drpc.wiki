# State transitions 

|             | Cancel    | RecvClose     | SendClose     | SendError[E]  | RecvError[E] | SendCloseSend | RecvCloseSend |
|-------------|-----------|---------------|---------------|---------------|--------------|---------------|---------------|
| open        | canceled  | term[RClosed] | term[SClosed] | term[Errored] | term[E]      | send-closed   | recv-closed   |
| send-closed | canceled  | term[RClosed] | term[SClosed] | term[Errored] | term[E]      | send-closed   | term[Mutual]  |
| recv-closed | canceled  | term[RClosed] | term[SClosed] | term[Errored] | term[E]      | term[Mutual]  | recv-closed   |
| term[X]     | term[X]   | term[X]       | term[X]       | term[X]       | term[X]      | term[X]       | term[X]       |
| canceled    | canceled  | canceled      | canceled      | canceled      | canceled     | canceled      | canceled      |

# Operation Results

Any operation can have one of four results:

- **Ok**: The operation does not fail due to the stream state, but it may fail due to network failures or state transitions while it is ongoing.
- **!Ok**: The operation is guaranteed to fail with some unspecified error.
- **EOF**: The operation is guaranteed to fail with an EOF sentinel error.
- **Canceled**: The operation is guaranteed to fail with some canceled sentinel error.

|               | MsgSend    | MsgRecv  |
|---------------|------------|----------|
| open          | Ok         | Ok       |
| send-closed   | !Ok        | Ok       |
| recv-closed   | Ok         | EOF      |
| term[Errored] | EOF        | !Ok      |
| term[SClosed] | !Ok        | !Ok      |
| term[RClosed] | !Ok        | EOF      |
| term[Mutual]  | EOF        | EOF      |
| term[X]       | EOF        | !Ok      |
| canceled      | EOF        | Canceled |

