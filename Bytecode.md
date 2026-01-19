## Instruction Info
| Type  | A   | B   | C   |
|-------|-----|-----|-----|
| A     | i26 |     |     |
| AB    | u8  | u18 |     |
| ABC   | u8  | u9  | u9  |


## Instruction Map
| Opcode       | Type    | A   | B   | C   |
|--------------|---------|-----|-----|-----|
| LOAD         | AB      |reg   |const|     |
| MOVE         | AB      |to    |from |     |
| RET          | A       |reg   |     |     |
| JMP          | A       |offset|     |     |
| CALL         | ABC     |return|fun  |args |
| ADD          | ABC     |reg   |lhs  |rhs  |
| SUB          | ABC     |reg   |lhs  |rhs  |
| DIV          | ABC     |reg   |lhs  |rhs  |
| MUL          | ABC     |reg   |lhs  |rhs  |
| EQ           | ABC     |reg   |lhs  |rhs  |
| LT           | ABC     |reg   |lhs  |rhs  |
| LE           | ABC     |reg   |lhs  |rhs  |
| SETU         | AB      |upval |val  |     |
| GETU         | AB      |reg   |upval|     |
| REFU         | A       |reg   |     |     |
| SET          | ABC     |obj   |key  |val  |
| GET          | ABC     |reg   |obj  |key  |
| SUPO         | ABC     |upval |key  |val  |
| GUPO         | ABC     |reg   |upval|key  |