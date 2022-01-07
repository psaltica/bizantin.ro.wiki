The following models are used in the `psaltica.sqlite3` database.

## Dates in the models
`TODO`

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
* `date_accuracy` - the degree to which the `date` is known (see [Dates in the model](#dates-in-the-model))
* `mode` - the melodic mode of the composition according to the 8 byzantine modes (see [Modes](#modes))
* `notes` - free text describing additional aspects of the composition

### Contributions
`TODO`

## `Author`