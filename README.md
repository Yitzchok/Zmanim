# Zmanim

> [!IMPORTANT]
> **Legacy project — no longer actively developed.**
>
> This project is retained for existing users, including applications that depend on its .NET Standard compatibility. Further feature development and ports of new KosherJava releases are not planned.
>
> For new projects, we recommend [Elyahu41/Kosher.Zmanim.NET](https://github.com/Elyahu41/Kosher.Zmanim.NET), available on NuGet as [`Kosher.Zmanim`](https://www.nuget.org/packages/Kosher.Zmanim). Thanks to Elyahu for continuing the work of bringing KosherJava to .NET.
>
> The newer library targets .NET 8 and .NET 10 and is not a drop-in replacement. See the migration guide below and the discussion in [issue #42](https://github.com/Yitzchok/Zmanim/issues/42).

## Migrating to Kosher.Zmanim

The newer port is based on KosherJava 3.1.0 and supports native .NET date and time types, additional astronomical calculators, and a more extensive Hebrew calendar API.

### 1. Update your package references

Ensure your application targets a compatible framework (.NET 8 or .NET 10 are the library's explicit targets). If you are targeting an older .NET Framework or .NET Standard application or library, you may need to retarget before migrating.

```sh
dotnet remove package Zmanim
dotnet add package Kosher.Zmanim
```

If your project directly references `Zmanim.NodaTime` or `Zmanim.Olson`, remove those references as well once they are no longer needed. The new library uses `TimeZoneInfo` rather than the `ITimeZone` abstraction; it does not require NodaTime.

### 2. Update calendar and location code

**Before (Zmanim):**

```csharp
using System;
using Zmanim;
using Zmanim.Utilities;
using Zmanim.TzDatebase;

var location = new GeoLocation("Lakewood, NJ", 40.08213, -74.20970,
    0, new OlsonTimeZone("America/New_York"));
var calendar = new ComplexZmanimCalendar(new DateTime(2026, 1, 1), location);

DateTime? sunrise = calendar.GetSunrise();
DateTime? sofZmanShma = calendar.GetSofZmanShmaGRA();
long shaahZmanis = calendar.GetShaahZmanisGra(); // milliseconds
```

This example uses the optional `Zmanim.NodaTime` package for its time zone.

**After (Kosher.Zmanim):**

```csharp
using System;
using Kosher.Zmanim;
using Kosher.Zmanim.Util;

var location = new GeoLocation("Lakewood, NJ", 40.08213, -74.20970,
    0, TimeZoneInfo.FindSystemTimeZoneById("America/New_York"));
var calendar = new ComprehensiveZmanimCalendar(location)
{
    LocalDate = new DateOnly(2026, 1, 1)
};

DateTimeOffset? sunrise = calendar.GetSunrise();
DateTimeOffset? sofZmanShma = calendar.GetSofZmanShmaGRA();
TimeSpan? shaahZmanis = calendar.GetShaahZmanisGRA();
```

### 3. Review API and behavior differences

| Zmanim | Kosher.Zmanim |
| --- | --- |
| `Zmanim`, `Zmanim.Utilities` | `Kosher.Zmanim`, `Kosher.Zmanim.Util` |
| `ComplexZmanimCalendar` | `ComprehensiveZmanimCalendar` |
| `DateWithLocation` | `LocalDate` and `GeoLocation` |
| `ITimeZone` | `TimeZoneInfo` |
| `DateTime?` (local clock time) | `DateTimeOffset?` (includes the location's UTC offset) |
| `long` temporal hours in milliseconds | `TimeSpan?` |
| `GetShaahZmanisGra()` | `GetShaahZmanisGRA()` |
| `GetChatzos()` | `GetChatzosHayom()` (review calculation settings) |
| `GetAlos72()` | `GetAlos72Minutes()` |
| `GetTzais()` | `GetTzaisGeonim8Point5Degrees()` |

These mappings are a starting point, not a complete API or behavioral compatibility guarantee.

- Returned `DateTimeOffset` values already include the location's offset at the event time. Use the value directly for comparisons and storage of instants, rather than reinterpreting it in the machine's local time zone.
- Check nullable results; some zmanim cannot be calculated at certain locations or times of year. Use `TimeSpan.TotalMilliseconds` if a downstream interface still requires a numeric duration.
- Review calculation defaults, including the default calculator (SunTimes in Zmanim, NOAA in Kosher.Zmanim), elevation settings, candle-lighting offsets, and the definition of chatzos. Results may differ even when corresponding methods have similar names.
- Before switching production applications, test representative dates and locations, including daylight saving transitions, high latitudes, and dates near the International Date Line. Validate results for your particular use case.

For more examples, Hebrew calendar APIs, and accuracy and testing information, see the [Kosher.Zmanim.NET README](https://github.com/Elyahu41/Kosher.Zmanim.NET#readme). Direct questions about the newer library to its own repository.

## About the original project

This project is a port of the [KosherJava Zmanim API](https://github.com/KosherJava/zmanim) developed by Eliyahu Hershfeld.

The _Zmanim_ ("times" referring to the calculations of time that govern the start and end time of Jewish prayers and holidays) project is a .NET API for generating zmanim from within .NET programs. The basis for most zmanim in this library is the sefer Yisroel Vehazmanim by Rabbi Yisroel Dovid Harfenes.

The original source code is available under the [LGPL license](LICENSE.md). Existing [Zmanim NuGet releases](https://www.nuget.org/packages/Zmanim) remain available.

**Accuracy disclaimer:** Due to atmospheric conditions (pressure, humidity and other conditions), calculating zmanim accurately is very complex. Atmospheric refraction can cause actual times to differ by minutes, and elevation can introduce further uncertainty. Neither this library nor numerical agreement with another implementation guarantees accuracy for practical halachic use. Verify appropriate times before relying on them.
