## Instruction Info
| Type  | A   | B   | C   |
|-------|-----|-----|-----|
| A     | i26 |     |     |
| AB    | u8  | u18 |     |
| ABC   | u8  | u9  | u9  |


## Instruction Map
| B | Opcode       | Type    | A   | B   | C   |
|---|--------------|---------|-----|-----|-----|
| 0 | LOAD         | AB      |reg   |const|     |
| 1 | MOVE         | AB      |to    |from |     |
| 2 | RET          | A       |reg   |     |     |
| 3 | JMP          | A       |offset|     |     |
| 4 | CALL         | ABC     |return|fun  |args |
| 5 | ADD          | ABC     |reg   |lhs  |rhs  |
| 6 | SUB          | ABC     |reg   |lhs  |rhs  |
| 7 | MUL          | ABC     |reg   |lhs  |rhs  |
| 8 | DIV          | ABC     |reg   |lhs  |rhs  |
| 9 | EQ           | ABC     |reg   |lhs  |rhs  |
| 10| LT           | ABC     |reg   |lhs  |rhs  |
| 11| LE           | ABC     |reg   |lhs  |rhs  |
| 12| SETU         | AB      |upval |val  |     |
| 13| GETU         | AB      |reg   |upval|     |
| 14| REFU         | A       |reg   |     |     |
| 15| SET          | ABC     |obj   |key  |val  |
| 16| GET          | ABC     |reg   |obj  |key  |
| 17| SUPO         | ABC     |upval |key  |val  |
| 18| GUPO         | ABC     |reg   |upval|key  |