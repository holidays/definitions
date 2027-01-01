# Holiday definitions

## 10.0.0

* Breaking: Belgium, Bulgaria, Malta and Serbia each get one region code instead of one per language. The language regions had identical dates and only translated the names, so each country now uses its majority language: `be` (Dutch, replaces `be_nl` and `be_fr`), `bg` (Bulgarian, replaces `bg_bg` and `bg_en`), `mt` (Maltese, replaces `mt_mt` and `mt_en`) and `rs` (Cyrillic, replaces `rs_cyrl` and `rs_la`). The removed codes are no longer valid regions. Holiday dates are unchanged. To keep names in another language, copy the old definition file and load it as a custom definition. [definitions issue-193](https://github.com/holidays/definitions/issues/193), [holidays issue-381](https://github.com/holidays/holidays/issues/381)

## 9.4.0

* Add `id` Indonesia national holidays; the per-year ones (Islamic holidays, Chinese New Year, Nyepi, Vesak) are listed for 2024-2027. [definitions pull-413](https://github.com/holidays/definitions/pull/413) (thanks to https://github.com/FSA-G)
* Fix `ca` first years, a duplicate, a rename and a non-statutory holiday, and observe weekend holidays per each province's and territory's statute instead of always on the Monday. [definitions pull-411](https://github.com/holidays/definitions/pull/411) (thanks to https://github.com/nathanshox)
* Add `kr` 노동절 (Labour Day) and make 제헌절 (Constitution Day) formal again from 2026. [definitions pull-412](https://github.com/holidays/definitions/pull/412) (thanks to https://github.com/wonjangcloud9)
* Make `kr` 제헌절 formal until 2007 and rename 석가탄신일 to 부처님오신날 from 2018. [definitions pull-414](https://github.com/holidays/definitions/pull/414) (thanks to https://github.com/wonjangcloud9)
* Add `kr` substitute holidays (대체공휴일) via a new `kr_substitute_holiday` function. [definitions issue-69](https://github.com/holidays/definitions/issues/69)
* Validate month definition fields: `mday`, `wday`, `week` and `function_modifier` must be integers in range, `type` must be a known type, region codes must be lowercase letters, digits and underscores, and names must not contain `#{`, backticks or control characters. No definition data changes. [definitions issue-407](https://github.com/holidays/definitions/issues/407)

## 9.3.0

* Add an optional `excluded_regions` key to holiday definitions, so a holiday listed for a parent region can skip specific subregions. Consumers need the matching library support ([holidays pull-528](https://github.com/holidays/holidays/pull/528), [go-holidays pull-34](https://github.com/holidays/go-holidays/pull/34)). See `doc/SYNTAX.md`. [definitions pull-403](https://github.com/holidays/definitions/pull/403)
* Exclude the 17 states that do not give state employees a paid Juneteenth holiday (including `us_hi`) from the formal `us` Juneteenth National Independence Day and list it as informal there instead; `us` and the observing states are unchanged. Exclusions apply to every year from 2021. [definitions pull-405](https://github.com/holidays/definitions/pull/405), [holidays issue-444](https://github.com/holidays/holidays/issues/444)
* Fix `au_tas` getting New Year's Day on a weekend 1 January and a duplicate on the following Monday; Tasmania now only gets the Monday, per the Statutory Holidays Act 2000 s 4(a). [definitions pull-404](https://github.com/holidays/definitions/pull/404), [definitions issue-37](https://github.com/holidays/definitions/issues/37)
* Pin `tr` Ramazan and Kurban Bayramı to the Diyanet dates for 2031-2035, fix the 2031 test dates, and add the second Ramazan Bayramı of 2033 (23-25 December) via a new `ramadan_feast_second_in_year` function. [definitions issue-55](https://github.com/holidays/definitions/issues/55)
* Add `cl` Día Nacional de los Pueblos Indígenas via a new `indigenous_peoples_day_cl` function. [definitions pull-397](https://github.com/holidays/definitions/pull/397) (thanks to https://github.com/aundurraga)
* Add per-language and per-script region names for countries with more than one official language or script. [definitions pull-399](https://github.com/holidays/definitions/pull/399) (thanks to https://github.com/toy)
* Reorder `index.yaml` so `si`, `sk` and `ve` get themselves as parent region instead of a meta region. [definitions pull-395](https://github.com/holidays/definitions/pull/395) (thanks to https://github.com/toy)
* Add `vn` Giỗ tổ Hùng Vương test dates for 2009, 2037 and 2038. [definitions pull-396](https://github.com/holidays/definitions/pull/396)

## 9.2.0

* Add `ma` Eid al-Fitr and Eid al-Adha, calculated from the Hijri calendar. [definitions pull-391](https://github.com/holidays/definitions/pull/391)
* Add `my` Hari Raya Puasa and Hari Raya Haji, calculated from the Hijri calendar and observed on the following Monday when they fall on a Sunday. [definitions pull-392](https://github.com/holidays/definitions/pull/392)

## 9.1.0

* Switch `tr` Ramazan and Kurban Bayramı to a calculated Hijri date instead of a hand-maintained per-year table, so they no longer silently disappear past 2030. [definitions pull-385](https://github.com/holidays/definitions/pull/385), [definitions issue-377](https://github.com/holidays/definitions/issues/377)
* Fix `vn` Giỗ tổ Hùng Vương test dates for 2018-2023; the 2018 date was wrong due to a lunar calendar leap-month bug. [definitions pull-386](https://github.com/holidays/definitions/pull/386), [definitions issue-150](https://github.com/holidays/definitions/issues/150)
* Shift observed `us` Independence Day off weekends for every region via a new `independence_day` function, replacing the `us_va`-only `to_weekday_if_weekend` shim; nearest weekday for most regions, the following Monday for `us_ri`, no shift for `us_tx`. [definitions pull-387](https://github.com/holidays/definitions/pull/387), [holidays issue-478](https://github.com/holidays/holidays/issues/478)

## 9.0.0

**Breaking**

* Remove the embedded `methods:` and `ruby:` blocks from all region files. Method bodies now live in each consuming library; `function:` and `observed:` names are unchanged. See `doc/SYNTAX.md`. [definitions pull-382](https://github.com/holidays/definitions/pull/382), [definitions pull-383](https://github.com/holidays/definitions/pull/383), [definitions issue-379](https://github.com/holidays/definitions/issues/379)

**Non-breaking** (results may change for the listed regions; no consumer code change needed)

* Add `cn` China statutory national holidays, with year ranges for the 2008 and 2025 reforms. 调休 make-up workdays are not modelled. [definitions pull-370](https://github.com/holidays/definitions/pull/370), [definitions issue-112](https://github.com/holidays/definitions/issues/112)
* Fix `jp` substitute holidays ignoring `year_ranges`, which made the 2019-only Reiwa accession dates recur every year. [definitions pull-368](https://github.com/holidays/definitions/pull/368), [holidays issue-366](https://github.com/holidays/holidays/issues/366)
* Fix `kr` 설날 연휴 (Seollal eve) resolving to the wrong year; now derived as the day before 설날. [definitions pull-371](https://github.com/holidays/definitions/pull/371), [holidays issue-388](https://github.com/holidays/holidays/issues/388)
* Fix `nz_sl` Southland Anniversary Day to Easter Tuesday and `nz_hb` Hawke's Bay Anniversary Day to the Friday before Labour Day. [definitions pull-375](https://github.com/holidays/definitions/pull/375), [definitions issue-260](https://github.com/holidays/definitions/issues/260)
* Restrict `ro` Boboteaza and Soborul Sfântului Ioan Botezătorul to 2024 onwards. [definitions pull-373](https://github.com/holidays/definitions/pull/373), [definitions issue-296](https://github.com/holidays/definitions/issues/296)
* Extend `tr` Ramazan and Kurban Bayramı through 2030. [definitions pull-376](https://github.com/holidays/definitions/pull/376), [definitions pull-378](https://github.com/holidays/definitions/pull/378), [definitions issue-377](https://github.com/holidays/definitions/issues/377)
* Add `de_be` Tag der Befreiung on 8 May 2025. [definitions pull-293](https://github.com/holidays/definitions/pull/293) (thanks to https://github.com/michaelem)
* Add informal Day of the Dead for `us` and `ca` on 1 and 2 November. [definitions pull-374](https://github.com/holidays/definitions/pull/374), [holidays issue-393](https://github.com/holidays/holidays/issues/393)
* Add a `de_mv` Internationaler Frauentag boundary test. [definitions pull-372](https://github.com/holidays/definitions/pull/372)
* Fix a `th` test date typo. [definitions pull-381](https://github.com/holidays/definitions/pull/381)

## 8.2.0

* Add `by` Belarus, with the nine non-working days set by the Labour Code plus Радуніца, the ninth day after Orthodox Easter, and the state holidays that remain ordinary working days marked informal, for [definitions pull-364](https://github.com/holidays/definitions/pull/364), reworked from [holidays pull-402](https://github.com/holidays/holidays/pull/402) (thanks to https://github.com/sania1801)
* Add `co` Día de Nuestra Señora del Rosario de Chiquinquirá, 9 July moved to the following Monday under the Emiliani law, a national holiday from 2026 under Law 2578, for [definitions pull-344](https://github.com/holidays/definitions/pull/344) (thanks to https://github.com/heysebitas)
* Update `pe` to Peru's official calendar, adding Batalla de Ayacucho and Batalla de Junín from 2022, Día de la Fuerza Aérea del Perú from 2023 and Batalla de Arica y Día de la Bandera from 2024, each dated from its first observance rather than its publication year, and correcting the names of Día de San Pedro y San Pablo and Combate de Angamos, for [definitions pull-365](https://github.com/holidays/definitions/pull/365) (thanks to https://github.com/juniorUsca)
* Mark `pe` Día de los Reyes Magos and Pascua as informal, since neither is a feriado. Peru now returns the official 16 national holidays, so callers relying on either of these as formal holidays will no longer receive them
* Fix `es_ga` Santiago Apóstol, which falls on 25 July and not 23, for [definitions pull-366](https://github.com/holidays/definitions/pull/366) (thanks to https://github.com/trumbitta)

## 8.1.0

* Add `ie` St Brigid's Day, the first Monday in February or 1 February when that day is a Friday, a public holiday from 2023, for [definitions issue-348](https://github.com/holidays/definitions/issues/348)
* Restore `sk` Deň Ústavy Slovenskej republiky and Deň boja za slobodu a demokraciu, which were removed entirely in 5.9.0 despite remaining state holidays in Slovak law
* Mark `sk` Deň Ústavy Slovenskej republiky as informal from 2024 and Deň boja za slobodu a demokraciu as informal from 2025, the years each stopped being a day of rest, for [definitions pull-288](https://github.com/holidays/definitions/pull/288) (thanks to https://github.com/lucialopuchova)
* Clarify that informal also covers holidays that remain in law but are ordinary working days
* Add `us_ut` Juneteenth observance rule, observed on June 19 when that is a Monday, the preceding Monday when June 19 is Tuesday through Friday, and the following Monday when it is a weekend, for [definitions pull-290](https://github.com/holidays/definitions/pull/290) (thanks to https://github.com/philipwritescode)
* Allow `region` as a custom method argument, matching what `doc/SYNTAX.md` has always documented

## 8.0.2

* Fix `sg` observed rule so Saturday holidays are no longer shifted back to Friday for [holidays issue-488](https://github.com/holidays/holidays/issues/488). New Year's Day, National Day and Christmas Day now use `to_monday_if_sunday`, matching the Ministry of Manpower rule that only a Sunday holiday gets a substitute
* Add `sg` Chinese New Year, Vesak Day, Hari Raya Puasa, Hari Raya Haji and Deepavali for [holidays issue-351](https://github.com/holidays/holidays/issues/351)
* Add `gb_sct` bank holiday for 15 June 2026 to mark the World Cup
* Add gov.uk-verified `gb` winter substitute day tests for 2021, 2023, 2027 and 2028 across `gb_eng`, `gb_nir` and `gb_sct`

## 8.0.1

* Fix `ph` National Heroes Day when August 31st falls on a Sunday for [definitions issue-345](https://github.com/holidays/definitions/issues/345)
* Fix `gb` Christmas and Boxing Day observed dates when Christmas falls on a Sunday for [holidays issue-396](https://github.com/holidays/holidays/issues/396)
* Add required `region_names` to `mc` to satisfy the ISO 3166 validation introduced in 8.0.0

## 8.0.0

* Rename Vietnam region code from `vi` to `vn` to follow ISO 3166-1 alpha-2 (`VI` is US Virgin Islands, `VN` is Vietnam) for [definitions issue-177](https://github.com/holidays/definitions/issues/177)
* Require all `region_names` to match the ISO 3166 standard with no exceptions (removed the internal escape hatch that previously allowed the non-standard `vi` code)

## 7.0.0

* Drop support for EOL Ruby 3.2; minimum supported version is now Ruby 3.3 (testing 3.3, 3.4, 4.0, ruby-head)
* Fix `nz` Canterbury Anniversary Day to the second Friday after the first Tuesday of November for [holidays issue-285](https://github.com/holidays/holidays/issues/285)
* Fix `lu` Whit Monday to fall on Monday (Easter Sunday + 50 days) instead of Sunday for [holidays issue-289](https://github.com/holidays/holidays/issues/289)
* Replace nil-returning year-gate functions with `year_ranges`
* Clarify that formal holidays are what is commonly called statutory holidays

## 6.1.1

* Fix `fr` test cases to match Pentecôte/Lundi de Pentecôte informal swap introduced in 6.1.0
* Fix `mc` Toussaint missing `observed` modifier and correct observed-day test cases
* Run contract tests (smoke + generated definition tests) in downstream CI instead of smoke-only

## 6.1.0

* Introduce `mc` (Monaco) region (thanks to https://github.com/abenhamdine)
* Fix `fr` Pentecote Sunday to be an official public holiday (thanks to https://github.com/abenhamdine)
* Fix `gb` Cornwall holidays for [holidays issue-160](https://github.com/holidays/holidays/issues/160)
* Fix `us_ga` April State Holiday for years post-2020 (thanks to https://github.com/joseph-carino)
* Add validation to ensure that all regions are represented in `index.yaml`
* Run downstream smoke tests instead of the full test suite on PR/push

## 6.0.2

* Fix `METHODS.yml` incorrect method name `to_the_next_weekday_after` to correct name `to_the_weekday_after`
* Update `SYNTAX.md` pre-existing methods list to document all methods defined in `METHODS.yml`

## 6.0.1

* Fix `bg` Easter Monday name to be distinct so corresponding holidays resolve correctly (thanks to https://github.com/nttzamos)
* Fix `cy` configuration issue with missing month entry causing incorrect holiday structure (thanks to https://github.com/nttzamos)

## 6.0.0

* Drop support for EOL Ruby versions; minimum supported version is now Ruby 3.2 (testing 3.2, 3.3, 3.4, 4.0, ruby-head)
* Add downstream integration test - run `holidays` Ruby project against definitions on every PR/push to catch downstream breakage early
* Introduce automated releases - bumping `VERSION.txt` and adding a matching `CHANGELOG.md` entry is now all that is required to trigger a new GitHub release on merge to `master`
* Update `au` AFL Grand Final public holiday dates through 2024 (thanks to https://github.com/gregoryfm)

## 5.9.0

* Fix `us` holidays for AL, PA, NE, and LA (thanks to https://github.com/philipwritescode)
* Update Friday before the AFL Grand Final public holiday (thanks to https://github.com/gregoryfm)
* Update `ro` - Add 'Boboteaza'
* Add Martin Luther King Jr. Day to `ups`
* Add 2028 one-time Berlin holiday to `de_be` (thanks to https://github.com/mar1u50)
* Introduce `cy` (Cyprus) region (thanks to https://github.com/nttzamos)
* Use Gregorian calendar for Bulgaria `bg` (thanks to https://github.com/nttzamos)
* Introduce `in` (India) region (thanks to https://github.com/Chiragasourabh)
* Make Christmas Eve a public holiday in `pl` (thanks to https://github.com/mareklipka)
* Add October 4 as new Italian national holiday to `it` (thanks to https://github.com/alepore)
* Update Slovak holiday definitions and dates for `sk` (thanks to https://github.com/MichalRemis)

## 5.8.0

* FIX: tasmania / nsw / vic do not observe on Monday
* FIX: anxac day
* Add tsx
* Update HK holiays
* Update Weltekindertag and some historical data

## 5.7.4

* Fix missing GR entry in index.yaml

## 5.7.3

* Fix stupid naming problem in Greece yaml file

## 5.7.2

* Fix `gr` in index countries

## 5.7.1

* Fix GitHub Actions
* Add Kenya correctly (thanks to https://github.com/bkmgit)
* Add Weltkindertag (thanks to https://github.com/dennisvandehoef)
* Add Nov 2 for `lt` (thanks to https://github.com/Brunas)
* Use correct country code for Greece (thanks to https://github.com/toy)
* Update Australian Queen/King public holiday (thanks to https://github.com/lairtonmendes)

## 5.7.0

* Add GitHub Actions
* Remove Travis CI config
* Black Consciousness holiday [br] (thanks to https://github.com/hbontempo-cw)
* NZ monarch change (thanks to https://github.com/michael-smith-nz)

## 5.6.2

* Fix tests for `gb` coronation of King Charles
* Fix spacing for `au` defs
* Fix `au_act` reconciliation day

## 5.6.1

* Fix `de` holiday for 'Tag der Deutschen Einheit' to correctly use `year_ranges` syntax

## 5.6.0

* Update `ca`, `ca_bc, `ca_nt, `ca_pe`, `ca_yt` for national truth and reconciliation day (thanks to https://github.com/danger-ranger)
* Update `au_act` with reconcilation day (thanks to https://github.com/mylestan)
* Update `lv` with ice hockey team bronze medal holiday (thanks to https://github.com/aleksandrs-ledovskis)
* Update `fr` region for Pentecote (thanks to https://github.com/skalimer0)
* Update for `gb` region for bank holidays (thanks to https://github.com/i2chris)
* Update for `de` region for tag der deutcshen (thanks to https://github.com/HanSolo72)
* Update for `dk` for store bededag (thanks to https://github.com/LarsDK)
* Update for `de_mv` for Internationaler Frauentag (thanks to https://github.com/jiveeee)
* Update for `gb` for King Charles bank holiday (thanks to https://github.com/ryanharkins)

## 5.5.0

* Update `si` region to add `novo leto` (thanks to https://github.com/vlakre)
* Add informal Mothering Sunday in UK+IE (thanks to https://github.com/ericcj)
* Add Juneteenth for `federalreserve` and `federalreservebanks` (thanks to https://github.com/kapil2004)
* Create `ke` region with initial holidays (thanks to https://github.com/bkmgit)
* Add planned 2023 ocurrence of Latvian Song and Dance festival (thanks to https://github.com/aleksandrs-ledovskis)
* Update `mx` holidays for accuracy (thanks to https://github.com/andres107)
* Add Juneteenth to NYSE calendar (thanks to https://github.com/vassilios)
* Add Matariki to `nz` (thanks to https://github.com/bagp1)
* Adds function to calculate shifting Ekka holiday (thanks to https://github.com/antonivanopoulos)
* change 9th of May dan pobjede to informal holiday (thanks to https://github.com/KristjanSever)
* Add AU National Day of Mourning (thanks to https://github.com/justinjones)
* Correct KE holidays indentation (thanks to https://github.com/hlascelles)
* Add QEII Memorial Bank Holiday (thanks to https://github.com/hlascelles)

## 5.4.1

* Add Platinum Jubilee bank holiday for 2022. (thanks to https://github.com/frankieroberto)
* Fix definitions tests.

## 5.4.0
Brunas
* Fix boxing day in `za` region
* Fix ANZAC day in `au_vic` region (thanks to https://github.com/evjan)
* Update `ar` region holidays for accuracy (thanks to https://github.com/elsupergomez)
* Add Juneteenth holiday for `us` and `federalreservebank` regions (thanks to https://github.com/Murphydbuffalo and https://github.com/pjsier)
* Add National Day for Truth and Reconciliation for `ca` region (thanks to https://github.com/Xipher7934)
* Fix Christmas observation in `ca_on` region (thanks to https://github.com/jeffmess)

## 5.3.1

Fix jp holidays from 2022.

* :+1: Reflects changes in Japanese holidays in 2021.(Thanks to https://github.com/ryosukeYamazaki)

## 5.3.0

Update many defitnions.

Definitions changes:

* Change name of Foundation Day in Western Australia to 'Western Austra…(Thanks to https://github.com/mattman)
* add Kazakh holidays(Thanks to https://github.com/Legomegger)
* Add AFL Grand final dates for 2018-2020(Thanks to https://github.com/anicholson)
* Add 2021 jp holiday(Thanks to https://github.com/ryosukeYamazaki)


## 5.2.0

Update many defitnions.

Definitions changes:

* Update hr.yaml(Thanks to https://github.com/KarloPletesImago)
* Terry Fox Day not a formal holiday(Thanks to https://github.com/tabbasi88)
* Added the Zibelemärit to the region ch_be(Thanks to https://github.com/hrigu)
* add "Lunes de Pascua Granada" to Catalunya holidays(Thanks to https://github.com/thefabbulus)
* Correcting observed Battle of the Boyne, N.Ireland (Problem occurs July 2020)(Thanks to https://github.com/qidane)
* Modify terry fox date test.
* Fix ch holidays.

## 5.1.0

Update many defitnions.

Definitions changes:

* Add Nigerian Holidays(Thanks to https://github.com/osioke)
* Add 2024 calendar year to Federal Reserve banks(Thanks to https://github.com/JeremiahChurch)
* Nunavut July 9th new statutory holiday from 2020(Thanks to https://github.com/tabbasi88)
* Add Ramadan & Sacrafice holidays in 2020(Thanks to https://github.com/saygun)
* Mark mexicans dates as informal(Thanks to https://github.com/arandilopez)
* Add May 1 and May 9 holidays for Luxembourg(Thanks to https://github.com/pmor)
* New Croatian holidays 2020(Thanks to https://github.com/KarloPletesImago)
* DE: adde new liberation day for Berlin 2020 only(Thanks to https://github.com/estani)
* Add Québec to provinces observing Canadian Thanksgiving(Thanks to https://github.com/rafbm)


## 5.0.1

No behavior change.

Commenting out a failing `it` test due to limitations of the current definition format. Unfortunately a holiday was added to the `it` region that falls on the same day as another existing region and we do not alwayd handle that in a uniform, consistent way. Currently there is no way to test that the _second_ region that is returned on a day is valid. Because of this I'm commenting out the test and moving forward. We'll need to add this functionality later.

I only caught this when releasing the ruby gem. This goes back once again to [this issue](https://github.com/holidays/definitions/issues/42) with how we can test against an actual implementation from this repository.

## 5.0.0

Major semver bump due to changes related to the `year_ranges` option. The following keys have been renamed:

* `before` is now `until`
* `after` is now `from`

The behavior of these two options has not changed. To read more about the reasons behind this change please see the [associated ADR](doc/architecture/adr-002.md).

Definitions changes:

* Fix typos and syntax on `th` defs
* Update Christmas-related holidays in `us` and `ca` (thanks to https://github.com/jonjonw)
* Add `it_rm` as `it` subregion (thanks to https://github.com/stephane)
* Update `it` subregions for accuracy (thanks to https://github.com/nolith and https://github.com/NatyDev)
* Add `ro` region (thanks to https://github.com/stephane)
* Update `il` and `ca` holidays for accuracy (thanks to https://github.com/ghiculescu)
* Add `lv` region (thanks to https://github.com/aleksandrs-ledovskis)
* Update `es` holidays (thanks to https://github.com/thefabbulus)
* Update `gb` region to fix May Day (thanks to https://github.com/LauraBondini)
* Update `hu` region for Easter accuracy (thanks to https://github.com/HuBandiT)

## 4.1.0

* Add new Emperor's Coronation Day holiday to `jp` (thanks to https://github.com/ttwo32)
* Add Thai Holidays (whoooo) (thanks to https://github.com/fabersky)
* Add Berlin's New International Women's Day to `de_be` (thanks to https://github.com/iGEL)
* Add Civic Holiday (Terry Fox Day) to `ca_mb` (thanks to https://github.com/akaspick)
* Fix Federal Reserve holidays for Independence Day (thanks to https://github.com/chadrschroeder)

## 4.0.0

Major semver bump due to changes in how non-standard regions will be handled going forward. Please see [issue-110](https://github.com/holidays/definitions/issues/110) for more details on this edge case and please also see the updates to our [SYNTAX guide](doc/SYNTAX.md#non-standard-regions) for the specified behavior going forward.

The following non-standard regions have been changed:

* `ecb_target` region changed to `ecbtarget`
* `federal_reserve` region changed to `federalreserve`
* `federal_reserve_banks` region changed to `federalreservebanks`
* `north_america_informal` region changed to `northamericainformal`
* `united_nations` region changed to `unitednations`
* `north_america` region changed to `northamerica`
* `south_america` region changed to `southamerica`

This change also includes updates to various other regions:

* Rename national sports day of `:jp` region from "体育の日" to "スポーツの日" (thanks to https://github.com/kunitoo)
* Fix 2020 `:jp` region holidays related tokyo olympics (thanks to https://github.com/kunitoo)
* Update Family Day date in `:ca_bc` region (thanks to https://github.com/roman-ih)
* Add Ukrainian holidays (`:ua` region code) (thanks to https://github.com/roman-ih)
* Add `federalreservebanks` region for observed bank holidays (thanks to Matt Hickman)

## 3.1.0

* Update `ch` to apply 'Neujahrstag' to overall region (thanks to https://github.com/phylor)
* Cosmetic spacing update for `us` definition, no behavior change

## 3.0.0

Major semver bump as the format for custom methods has been changed to complete [issue-24](https://github.com/holidays/definitions/issues/24). Downstream consumers will need to update to be able to parse them. However there are **no behavior changes** with this update.

In summary: we have switched to language-specific custom methods. Instead of a plain `source` field you will need a specific language implementation, e.g. `ruby`, `golang`, etc.

Currently we only have `ruby` but we can now expand these definitions for use in other languages. Please see the [custom methods ADR](doc/architecture/adr-001.md) for more in-depth information on why this change was made.

You can also view the updated ['Methods' section in the SYNTAX doc](doc/SYNTAX.md#methods) for more info and examples.

## 2.5.3

* Add missing `observed` logic for 'St. Patricks Day' in `gb_nir`

## 2.5.2

* Fix `de` issue cause by undefined `year_ranges` behavior in syntax

## 2.5.1

* Fix Federal Reserve Independence Day tests

## 2.5.0

* Change Emperor's Birthday for `jp` definitions (thanks to https://github.com/ttwo32)
* Add German Reformation  to four more states starting in 2018 (thanks to https://github.com/jensberke)
* Add 'La Mercè' to official holidays in Catalunya, Spain (thanks to https://github.com/fabersky)
* Fix Federal Reserve Saturday holidays (thanks to https://github.com/mikecanann)
* Fix the CoC link in CONTRIBUTING doc
* Remove ruby 2.2 and add ruby 2.5 to travis tests

## 2.4.0

* Add new holidays for Canada (thanks to https://github.com/alejandrok5)

## 2.3.0

* Fix typo in `:at` definitions (thanks to https://github.com/AlexMarold)
* Add holidays for Jersey and Guernsey (thanks to https://github.com/timkrins)
* Update Travis config to fix build issues related to imminent release of ruby 2.5

## 2.2.1

* Small updates to tests in the `:de` regions. No behavior changes.

## 2.2.0

* Audit provincial holidays in Canada (thanks to https://github.com/slucaskim)
* Add civic holiday for `ca_pe`  (thanks to https://github.com/slucaskim)
* Correct reformation day for `de` (thanks to https://github.com/spaceneedle2019)

## 2.1.1

* Comment out test for `추석` until a discussion can be had in [issue 69](https://github.com/holidays/definitions/issues/69) (nice)

## 2.1.0

Update the following regions:

* `ca_ab` - change 'Heritage Day' to informal
* `kr` - Update '추석 연휴' and `설날 연휴` for accuracy
* `cl` - Add 'San Pedro y San Pablo', update 'Encuentro de Dos Mundos', and add 'Día de las Iglesias Evangélicas y Protestantes'

## 2.0.0

* Update `tr`, `fedex` for accuracy
* Completely change the test format to no longer use ruby source code! Hooray! This should cause no behavior differences,
  any differences or changes in behavior should be considered a regression.

## 1.7.1

A small bugfix that resolves the naming issues of two regions in the 'index.yaml' file. No other outward changes.

## 1.7.0

Here are the changes:

* Add Estonian definitions
* Enhance France definitions
* Correct and enhance German definitions
* Enhance Portuguese definitions
* Add Malta definitions
* Add Serbian definitions
* Add Georgian definitions
* Use Orthodox easter calculations in appropriate regions
* Add Russian definitions
* Add Turkey definitions
* Enhance US definitions (lots of individual US states!)
* Update South Australian definitions

## 1.6.1

* Update `ca` test for correctness. See below for more information.

Unfortunately due to our current setup it is possible for definitions/tests in this repository to appear 'valid' but only
fail when we run them in the actual ruby holidays repo. This is a known issue (#42) and needs to be addressed.

In the meantime, this is a bugfix release to ensure we can release v5.6.0 of the ruby repo.

## 1.6.0

Updates to the following Canadian regions: `ca_ab, ca_bc, ca_mb, ca_nt, ca_nu, ca_on, ca_sk, ca_yt, ca_pe`

## 1.5.1

* Fix error in `fedex` custom method `day_after_thanksgiving`

## 1.5.0

* Update NYSE to fix observed NYD
* Use native language for KR
* Use native language for VI
* Update AU definitions for accuracy
* Update KR definitions to include lunar holiday calculations
* Add VI definitions

## 1.4.0

* :au - corrects holidays for certain regions
* :vi - reports holiday names in Vietnamese instead of English, adds 1 additional holiday (Giỗ tổ Hùng Vương)

## 1.3.0

* Add Travis badge to README
* Add Tunisian holidays
* Correct various Australian holidays
* Updates various German regions to be more accurate
* Changed 'nf' to 'nl' for Newfoundland & Labrador
* Changed 'yk' to 'yt'kkk

## 1.2.1

* Fix syntax and test errors in au and ca def tests

## 1.2.0

* updates jp defs to fix 'Foundation Day' name
* Fix ca defs for observed holidays
* Update au defs to have Christmas and Boxing Day for all of Australia instead of just individual territories
* Update ie defs to consolidate "St Stephen's Day" to use common method instead of custom method

## 1.1.0

* Add HK definitions
* Add KR definitions
* Fix small bug in JP definitions

## 2016 1.0.0

Initial creation of this repository

This contains all of the definitions currently in the holidays repository but split out into its own repository. It will
be added as a submodule of the ruby repository, which will be responsible for generating its final classes.

The idea is that we will have repositories for multiple languages and each language is responsible for using the definitions
as it sees fit.
