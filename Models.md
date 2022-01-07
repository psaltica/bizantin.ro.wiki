The following models are used in the `psaltica.sqlite3` database.

## Dates in the models
Some models have a `date` field in order to date and chronologically sort entities. For recent entries (e.g. compositions in the 20th century, recent publications) it is fairly easy to attribute accurate dates. Nevertheless, some entries (especially old compositions) might prove challenging to precisely date. For this reason, the `date_accuracy` numerical field is introduced. It can take one of the following five values:

| `date_accuracy` | Accuracy | Description |
|--|--|--|
| `0` | Day | The `date` field is accurate up to and including the day component. This is the best case scenario. |
| `1` | Month | The `date` field is accurate up to and including the month component. |
| `2` | Year | The `date` field is accurate up to and including the year component. |
| `3` | Decade | The `date` field is accurate up to and including the decade (e.g. any year value from 1980 to 1989 will represent the 80's with this `date_accuracy`). |
| `4` | Century | The `date` field is accurate up to and including the century (e.g. any year from 1701 to 1800 will represent the 18th century with this `date_accuracy`). |

To be valid, a `date` value must always be accompanied by a `date_accuracy` value. Never read `date` values is isolation since they might be very misleading.

### Examples of dates
For completion, here are a few examples:

| `date` | `date_accuracy` | Actual date of the entry |
|--|--|--|
| `2021-10-03` | `1` | November, 2021 |
| `2021-10-15` | `1` | November, 2021 |
| `1987-01-06` | `0` | 6th of January, 1987 |
| `1400-01-01` | `4` | 14th century |
| `1745-01-01` | `3` | 1740's (i.e. from 1740 to 1749) |
| `1745-01-01` | `2` | year 1745 |

## Modes
`TODO`

## `Composition`
The `Composition` model represents an abstract musical text or score. It does not represent the physically or digitally published score, but rather the existence of a certain musical composition by a certain author with certain particularities. The following attributes are defining a `Composition` entity:

* `id`
* `lang` - the native language of the composition
* `title` - the composition title in the native language `lang`
* `title_translations` - alternative title translations in various languages
* `author` - a reference to an [`Author`](#Author) entity who composed the musical text
* `original` - a reference to another `Composition` entity which was the basis for the current `Composition` (see [Contributions](#contributions) below)
* `contribution` - the type of contribution that the `author` brought to the `original` through the current `Composition` (see [Contributions](#contributions) below)
* `date` - the date of the composition
* `date_accuracy` - the degree to which the `date` is known (see [Dates in the models](#dates-in-the-models))
* `mode` - the melodic mode of the composition according to the 8 byzantine modes (see [Modes](#modes))
* `notes` - free text describing additional aspects of the composition

### Contributions
`TODO`

## `Author`