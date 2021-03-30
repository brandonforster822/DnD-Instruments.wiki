# Database Schema
[Link to schema](https://drawsql.app/app-academy-30/diagrams/dnd-instruments/embed)

***

## `USERS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `username` | varchar | not null, unique |
| `email` | varchar | not null, unique      |
| `hashedPassword` | varchar | not Null|

## `MAPS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `imgLink` | String | not null |
| `userId` | Integer | not Null |

## `CHARACTERS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `name` | Integer| Pk, not null   |
| `level` | Integer | not null |
| `classId` | Integer | not null |
| `raceId` | Integer | not null |
| `backgroundId` | Integer | not null |
| `alignmentId` | Integer | not null |
| `level` | Integer | not null |
| `proficiencies` | varchar(5000) | not null |
| `languages` | varchar(2000) | not null |
| `personalityTraits` | varchar(500) | not null |
| `ideals` | varchar(500) | not null |
| `bonds` | varchar(500) | not null |
| `flaws` | varchar(500) | not null |
| `userId` | Integer | not null |

## `ABILITYLEVELS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `strength` | Integer | not null |
| `dex` | Integer | not null |
| `constitution` | Integer | not null |
| `intelligence` | Integer | not null |
| `wisdom` | Integer | not null |
| `charisma` | Integer | not null |
| `characterId | Integer | not null, unique |

## `SAVINGTHROWS`

| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `savingThrowOneId` | Integer | not null |
| `savingThrowTwoId` | Integer | not null |
| `characterId | Integer | not null, unique |

## `SKILLS`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `skillOneId` | Integer | not null |
| `skillTwoId` | Integer | not null |
| `skillThreeId` | Integer | not null |
| `skillFourId` | Integer | not null |
| `characterId | Integer | not null, unique |

## `INVENTORY`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `inventoryItemId` | Integer | not null |
| `characterId | Integer | not null, unique |

## `TRAITS`
| Column Name | Data Type | Details     |
| :---:        |    :----:   |          :---: |
| `id` | Integer| Pk, not null   |
| `traitId` | Integer | not null |
| `characterId | Integer | not null, unique |