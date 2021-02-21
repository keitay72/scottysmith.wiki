### `User`
| column name      | data type | details                    |
| :---:            |   :---:   |                      :---: |
| `id`             | `integer` | `not null`, `primary key`  |
| `firstName`      | `varChar` | `not null`                 |
| `lastName`       | `varChar` | `not null`                 |
| `wallet`         | `integer` | `not null`                 |
| `email`          | `varChar` | `not null`, `unique: true` |
| `hashedPassword` | `varChar` | `not null`                 |
| `createdAt`      | `date`    | `not null`                 |
| `updatedAt`      | `date`    | `not null`                 |

### `Portfolio`
| column name | data type | details                    |
| :---:       |   :---:   |                      :---: |
| `id`        | `integer` | `not null`, `primary key`  |
| `stockName` | `varChar` | `not null`, `unique: true` |
| `symbol`    | `varChar` | `not null`, `unique: true` |
| `shares`    | `integer` | `not null`                 |
| `equity`    | `integer` | `not null`                 |
| `price`     | `integer` | `not null`                 |
| `userId`    | `integer` | `not null`, `foreign key`  |
| `createdAt` | `date`    | `not null`                 |
| `updatedAt` | `date`    | `not null`                 |

### `Watchlist`
| column name | data type | details                    |
| :---:       |   :---:   |                      :---: |
| `id`        | `integer` | `not null`, `primary key`  |
| `listName`  | `varChar` | `not null`, `unique: true` |
| `userId`    | `integer` | `not null`, `foreign key`  |
| `createdAt` | `date`    | `not null`                 |
| `updatedAt` | `date`    | `not null`                 |

### `BuyOrder`
| column name | data type | details                    |
| :---:       |   :---:   |                      :---: |
| `id`        | `integer` | `not null`, `primary key`  |
| `stockName` | `varChar` | `not null`, `unique: true` |
| `symbol`    | `varChar` | `not null`, `unique: true` |
| `price`     | `integer` | `not null`                 |
| `shares`    | `integer` | `not null`                 |
| `status`    | `varChar` | `not null`                 |
| `userId`    | `integer` | `not null`, `foreign key`  |
| `createdAt` | `date`    | `not null`                 |
| `updatedAt` | `date`    | `not null`                 |

### `SellOrder`
| column name | data type | details                    |
| :---:       |   :---:   |                      :---: |
| `id`        | `integer` | `not null`, `primary key`  |
| `stockName` | `varChar` | `not null`, `unique: true` |
| `symbol`    | `varChar` | `not null`, `unique: true` |
| `price`     | `integer` | `not null`                 |
| `shares`    | `integer` | `not null`                 |
| `status`    | `varChar` | `not null`                 |
| `userId`    | `integer` | `not null`, `foreign key`  |
| `createdAt` | `date`    | `not null`                 |
| `updatedAt` | `date`    | `not null`                 |