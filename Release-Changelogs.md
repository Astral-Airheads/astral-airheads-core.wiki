# Release changelogs

This documentation page contains the changelogs for each version released into NuGet or GitHub. (since this is an open-source library, changelogs for the next version are also added here.)

## v0.0.2

Sarap bogchi ko. Second release nanaman, kapagod.
So here are the new + updated features:
- Improve logger code that handles logging destinations
- Added colors to log messages
- Prevent AddInManager from adding and loading an existing add-in if it's already added
- Added the new "ObservableConcurrentBag{T}"
- Added "Requires.NotNullOrEmpty(string? value, string? paramName = null)"
- Added "Requires.NotNullOrEmpty(IEnumerable{T}? values, string? paramName = null)"
- New useless interface called "IInitializable"
- New useless interface called "IConfigurationProvider"
- New useless interface called "ISchedule"
- New useless interface called "IScheduledTask"
- New useless interface called "IScheduler"
- New useless interface called "ICacheProvider"

## v0.0.1

This is the first release of the library to the official NuGet repository.
All you gotta need to know is we have:
- Logging (of course)
- An random observable "List{T}"
- An "ConcurrentBag" that can remove items from the collection
- Basic validation methods
- Some others that i'm too lazy to add into this list.
