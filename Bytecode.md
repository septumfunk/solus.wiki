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
| 9 | NEG          | AB      |reg   |rhs  |     |
| 10| EQ           | ABC     |inv   |lhs  |rhs  |
| 11| LT           | ABC     |inv   |lhs  |rhs  |
| 12| LE           | ABC     |inv   |lhs  |rhs  |
| 13| SETU         | AB      |upval |val  |     |
| 14| GETU         | AB      |reg   |upval|     |
| 15| REFU         | A       |reg   |     |     |
| 16| NEW          | A       |reg   |     |     |
| 17| SET          | ABC     |obj   |key  |val  |
| 18| GET          | ABC     |reg   |obj  |key  |
| 19| SUPO         | ABC     |upval |key  |val  |
| 20| GUPO         | ABC     |reg   |upval|key  |