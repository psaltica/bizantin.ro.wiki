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

## Byzantine modes
Each composition is assigned one or more of the 8 byzantine modes. the `mode` numerical field is used for this purpose and it functions as a bit field over an 8-bit value. Each of the 8 bits represents one of the 8 modes, in the following way:

| `mode` | Byzantine mode |
|--|--|
| `0b00000001` | 1st mode |
| `0b00000010` | 2nd mode |
| `0b00000100` | 3rd mode |
| `0b00001000` | 4th mode |
| `0b00010000` | 5th or plagal of the 1st mode |
| `0b00100000` | 6th or plagal of the 2nd mode |
| `0b01000000` | 7th or plagal of the 3rd mode |
| `0b10000000` | 8th or plagal of the 4th mode |

In practice, certain compositions might use more than one mode, in which case the values can be combined. For example a `mode` value of `0b10110001` would be assigned to a composition who uses the 1st, 5th, 6th and 8th modes.

# Models
## `Author`
The `Author` model represents either an individual or a group, to which works are attributed through various other models. The following fields are defined for an `Author` entity:

* `id`
* `lang` - the native languages of the `name` of the entry
* `name` - the author name in the native language `lang`
* `name_translations` - alternative name translations in various languages
* `members` - a list of members which are also of type `Author`

## `Composition`
The `Composition` model represents an abstract musical text or score. It does not represent the physically or digitally published score, but rather the existence of a certain musical composition by a certain author with certain particularities. The following attributes are defining a `Composition` entity:

* `id`
* `lang` - the native language of the composition
* `title` - the composition title in the native language `lang`
* `title_translations` - alternative title translations in various languages
* `author` - a reference to an [`Author`](#Author) entity who composed the musical text
* `original` - a reference to another `Composition` entity which was the basis for the current `Composition` (see [Contribution](#contribution-types) below)
* `contribution` - the type of contribution that the `author` brought to the `original` through the current `Composition` (see [Contribution types](#contribution-types) below)
* `date` - the date of the composition
* `date_accuracy` - the degree to which the `date` is known (see [Dates in the models](#dates-in-the-models))
* `mode` - the melodic mode of the composition according to the 8 byzantine modes (see [Byzantine modes](#byzantine-modes))
* `category` - a reference to a [`Category`](#category) which helps classify the composition in certain categories
* `notes` - free text describing additional aspects of the composition

### Contribution types
Many of the compositions are not in fact original compositions but rather translations or modifications of previous works. To be able to track these contributions, the `original` and `contribution` fields are introduced.

The `contribution` field allows three values, representing one of the following contribution types:
* `C` for original works where the author **c**omposed the composition,
* `T` for translation contributions where the author **t**ranslated an existent composition, and
* `P` for any other kind of modification and **p**rocessing contributions done by the author on an existent composition, resulting in a new musical text.

In case of `T` and `P` contribution types, the `original` field refers to the existing musical text which formed the basis of the contribution. In some cases, the original text is not available, thus the `original` field might be empty.

## `Category`
