# Changelog

## [0.21.0](https://github.com/Simon-Dirks/erfgoedzoeker/compare/erfgoedzoeker-v0.20.0...erfgoedzoeker-v0.21.0) (2026-12-15)


### Features

* (temporarily) support client-side facet filtering ([40e9ad6](https://github.com/Simon-Dirks/erfgoedzoeker/commit/40e9ad61bffaeef21f27f034c42a380a42bf5c78))
* add pagination to referring nodes widget ([b6ba8ef](https://github.com/Simon-Dirks/erfgoedzoeker/commit/b6ba8ef48e37e9919f7aacb9fcc334ede1d58c4a))
* configure widgets for addressCountry, latitude and longitude ([e579bc2](https://github.com/Simon-Dirks/erfgoedzoeker/commit/e579bc21bbe0b9c944c77887ce7a3d4434dc52f2))
* force nl as language for GraphQL requests ([d4b2dc0](https://github.com/Simon-Dirks/erfgoedzoeker/commit/d4b2dc0619726ae835df22ef348a7ff35def102b))
* hide all filters if there are no search results ([e2360c5](https://github.com/Simon-Dirks/erfgoedzoeker/commit/e2360c5c44a614d0908528513cf60c04b76ccdaf))
* only show Boerenbont through forcedFilters ([283f79b](https://github.com/Simon-Dirks/erfgoedzoeker/commit/283f79baa903d08a99208c2753b714420cef782b))
* reset page when switching views ([7b0ac00](https://github.com/Simon-Dirks/erfgoedzoeker/commit/7b0ac0055c0810b92485fa4c81280bb145580e30))
* update config schema examples ([b0670dd](https://github.com/Simon-Dirks/erfgoedzoeker/commit/b0670dda7ce049e81e87927bd1140e781fc8f35b))
* update GraphQL endpoint ([9d1bbbb](https://github.com/Simon-Dirks/erfgoedzoeker/commit/9d1bbbb60f3bb1a12696cadff1c4cf3a968e2c06))
* update GraphQL schema ([7f4c430](https://github.com/Simon-Dirks/erfgoedzoeker/commit/7f4c43061fb620143d1caee203f6b120fc05a8c7))
* update GraphQL schema ([aa2f511](https://github.com/Simon-Dirks/erfgoedzoeker/commit/aa2f511d482e4470680bfc72dc9f960a30f1620e))
* update GraphQL schema ([979e89b](https://github.com/Simon-Dirks/erfgoedzoeker/commit/979e89bc6250b5fa7819c73b5cc6b57a4b995377))
* update GraphQL schema ([4c8e25d](https://github.com/Simon-Dirks/erfgoedzoeker/commit/4c8e25d85ae9ea2680816d8e104d4343c1b3acd6))
* update placeholder image when image loading fails ([eb6dc79](https://github.com/Simon-Dirks/erfgoedzoeker/commit/eb6dc79e2b43934dad78480e3801c60d20beadc1))
* update WIP banner text ([24fdb82](https://github.com/Simon-Dirks/erfgoedzoeker/commit/24fdb8248533862d3b4f4531acbf5d812da53901))
* update WIP banner text ([93a2762](https://github.com/Simon-Dirks/erfgoedzoeker/commit/93a2762df9e7732aa8da18a18da5cc6cf12fcde5))
* update WIP banner text ([a78d5cc](https://github.com/Simon-Dirks/erfgoedzoeker/commit/a78d5cc0d71ee893e139341d21ababf384f3b79d))
* update z-index of WIP banner ([58dc7bc](https://github.com/Simon-Dirks/erfgoedzoeker/commit/58dc7bc21c7cf4e2aff9f72cc7355d7038481c58))


### Bug Fixes

* resolve styling issue where a white strip was shown for nodes in the grid view ([6c80ead](https://github.com/Simon-Dirks/erfgoedzoeker/commit/6c80ead032b5b17c3c66484eda1ef793bcef50af))

## [0.20.0](https://github.com/Simon-Dirks/erfgoedzoeker/compare/erfgoedzoeker-v0.19.0...erfgoedzoeker-v0.20.0) (2026-11-11)


### Features

* add hash icon to icon registry ([c6646f5](https://github.com/Simon-Dirks/erfgoedzoeker/commit/c6646f5446c44dd388501e164ff1f9353b108287))
* add identifier-widget ([d921a6c](https://github.com/Simon-Dirks/erfgoedzoeker/commit/d921a6c9838be8431f6e35f27ec9d80c2ac83aa3))
* add size-widget ([a824164](https://github.com/Simon-Dirks/erfgoedzoeker/commit/a8241645ca53e3c738f2eb206daf5837630355ef))
* allow closing/hiding WIP banner ([48e72dd](https://github.com/Simon-Dirks/erfgoedzoeker/commit/48e72dd6c7b4699e209f05e082beb8ae074ddbc5))
* clear (all) filters through UI ([08ff930](https://github.com/Simon-Dirks/erfgoedzoeker/commit/08ff930f6a1a4d6490b5dd4ea11c5d25f01e0843))
* configure sameAs presentation ([2fadbed](https://github.com/Simon-Dirks/erfgoedzoeker/commit/2fadbed526f5750653442c542cca7705f71a4169))
* format facet counts ([e8b0250](https://github.com/Simon-Dirks/erfgoedzoeker/commit/e8b0250f14062ee0cdccdbb616fab9880ad9683d))
* hide authority and fetchedAt fields ([7b5cc3e](https://github.com/Simon-Dirks/erfgoedzoeker/commit/7b5cc3e60340f348544624b4df1c878f7d9fbac6))
* hide contributor ([f53ee98](https://github.com/Simon-Dirks/erfgoedzoeker/commit/f53ee98362a58e8b8147e2c301d10dc1367e696e))
* hide sameAs ([1160226](https://github.com/Simon-Dirks/erfgoedzoeker/commit/1160226155e25eb1911764f7e8bda35222430037))
* hide some identifiers for Tracé items ([0e44d42](https://github.com/Simon-Dirks/erfgoedzoeker/commit/0e44d4262bb810e9f212b3d7965a0e3653166af9))
* remove creator widget ([890e4ee](https://github.com/Simon-Dirks/erfgoedzoeker/commit/890e4eed49f650c90ed58c7198268f16c192c176))
* remove drop shadow from error alert ([2569f5f](https://github.com/Simon-Dirks/erfgoedzoeker/commit/2569f5f005d2104d6b47481f9bee8273836e43d9))
* reorder facets ([702c672](https://github.com/Simon-Dirks/erfgoedzoeker/commit/702c672e0b161bceb376f2f71f7909ccf1f28f63))
* show full links instead of only host name ([a7a9d80](https://github.com/Simon-Dirks/erfgoedzoeker/commit/a7a9d807752ddf108d835dd9994e44f9f755443d))
* show grid view by default ([8b7cca7](https://github.com/Simon-Dirks/erfgoedzoeker/commit/8b7cca7478d30f9bbaeffd193fc36a780555f011))
* truncate long links ([6c16f12](https://github.com/Simon-Dirks/erfgoedzoeker/commit/6c16f125d86c9193975e760d5a49448c0d75dc31))
* tweak how alternateName is presented ([2ee8f8e](https://github.com/Simon-Dirks/erfgoedzoeker/commit/2ee8f8e1baee5349f46af3c56e2290aba7eb5e31))
* tweak size property label ([160aeda](https://github.com/Simon-Dirks/erfgoedzoeker/commit/160aedaaab90b97a8a84103e966cfcc279f0564c))
* update back to search label ([ae4aa9d](https://github.com/Simon-Dirks/erfgoedzoeker/commit/ae4aa9d27b2a54077f972feeca10cdbfaf36d166))
* update GraphQL schema ([c049d34](https://github.com/Simon-Dirks/erfgoedzoeker/commit/c049d3413e42b35b209cb8d7289372b2d25b018e))
* update GraphQL schema ([221087a](https://github.com/Simon-Dirks/erfgoedzoeker/commit/221087ae2928e26429e3cf8075a5aa63ce8b6482))
* update GraphQL schema ([b361f9e](https://github.com/Simon-Dirks/erfgoedzoeker/commit/b361f9e0a8739fb26d23c965dcb08835dee29381))
* update GraphQL schema ([bf5c841](https://github.com/Simon-Dirks/erfgoedzoeker/commit/bf5c84169af43ae93c4030905be378472a775a2c))
* update property labels ([23a2738](https://github.com/Simon-Dirks/erfgoedzoeker/commit/23a2738723e1dea8c1f2f49c28a2d29d75872dff))
* update search error text ([74fefec](https://github.com/Simon-Dirks/erfgoedzoeker/commit/74fefec4cfb1641062432d6c056f53d07bf07ea5))
* use associatedMedia if no IIIF manifest is present in media widget ([2fc8a53](https://github.com/Simon-Dirks/erfgoedzoeker/commit/2fc8a5331008bd61729c649bc03e23d6849a901e))
* use identifier widget ([17bbe23](https://github.com/Simon-Dirks/erfgoedzoeker/commit/17bbe2301ced96e92aac9c0a89743034df03fdad))
* use publisher as organization facet instead of dataset ([7a7967c](https://github.com/Simon-Dirks/erfgoedzoeker/commit/7a7967c3704e52b467e8c55839df4e4fb7a0e4c6))
* use publisher instead of dataset on details page ([0828e8d](https://github.com/Simon-Dirks/erfgoedzoeker/commit/0828e8d630673c367f943d80d81f38db262ec109))


### Bug Fixes

* allow link clicking in dynamic widgets ([3799eff](https://github.com/Simon-Dirks/erfgoedzoeker/commit/3799effaaa4a982311625cc4ba524c24553266fc))
* fix issue with active facet badge overlapping facet label ([6e41ebb](https://github.com/Simon-Dirks/erfgoedzoeker/commit/6e41ebb41dda1930cbfe8c8fab359fb68d85f701))
* fix issue with Leaflet marker cluster group plugin not working in production environments ([a2c8cac](https://github.com/Simon-Dirks/erfgoedzoeker/commit/a2c8cac0ff1a25547e1d175959841c20bba64713))
* fix WCAG contrast issue ([7ec2f79](https://github.com/Simon-Dirks/erfgoedzoeker/commit/7ec2f793866195ebac19acc7c1e5d57016bc0027))
* include measured part in size labels ([3261c5f](https://github.com/Simon-Dirks/erfgoedzoeker/commit/3261c5f8ffa4e8b3d50b122d0417d605b8b058b9))
* preserve multiple values in GraphQL normalization ([57178c0](https://github.com/Simon-Dirks/erfgoedzoeker/commit/57178c0a038d33f4d3497a8500c28ee4817ec916))
* support date range formatting ([dc4eae2](https://github.com/Simon-Dirks/erfgoedzoeker/commit/dc4eae227c5c68cf76a4f2db83aa0e7b5f38f4dd))

## [0.19.0](https://github.com/Simon-Dirks/erfgoedzoeker/compare/erfgoedzoeker-v0.18.0...erfgoedzoeker-v0.19.0) (2026-10-29)


### Features

* add acknowledgements to home page ([76120b0](https://github.com/Simon-Dirks/erfgoedzoeker/commit/76120b04535b5c5444f0a15b23207d4939a23c57))
* add meta tags ([c1a06bf](https://github.com/Simon-Dirks/erfgoedzoeker/commit/c1a06bf307e9bb5fcd2d5940dafa53839ceeda0d))
* add work-in-progress banner ([f00bdd5](https://github.com/Simon-Dirks/erfgoedzoeker/commit/f00bdd5708623bd85d3b2107d8185631ca02bc8e))
* block search engine crawling ([c63d542](https://github.com/Simon-Dirks/erfgoedzoeker/commit/c63d542b9afa60e92c72a22fadbbcb8cfa02970c))
* dynamically add padding at bottom of page based on wip-banner height ([fea953c](https://github.com/Simon-Dirks/erfgoedzoeker/commit/fea953c0aedd4ab069c1e715e23e0528af693409))
* tweak acknowledgements styling ([b9f363d](https://github.com/Simon-Dirks/erfgoedzoeker/commit/b9f363d1536a2bc81d8436552b3468fa5bf41045))
* update acknowledgements text ([a97cb4c](https://github.com/Simon-Dirks/erfgoedzoeker/commit/a97cb4cffd370e10e592a59192111c2222fc0bb9))
* update acknowledgements text ([092b473](https://github.com/Simon-Dirks/erfgoedzoeker/commit/092b4732e28fd97f0f609af52ed4b0912d4cdf1e))
* update banner GitHub link ([24a452b](https://github.com/Simon-Dirks/erfgoedzoeker/commit/24a452b7de1b1c051da3711db9a274f8294eb229))
* update GraphQL schema ([814f0dc](https://github.com/Simon-Dirks/erfgoedzoeker/commit/814f0dc710fb34344b47111de48ddbd43848a8a7))
* use live GraphQL endpoint ([52e8c57](https://github.com/Simon-Dirks/erfgoedzoeker/commit/52e8c573125cf76eb14ad1e4c0ddb99a29a88210))


### Bug Fixes

* resolve issue with parsing dates outside of JS Date range ([0275dce](https://github.com/Simon-Dirks/erfgoedzoeker/commit/0275dce99de49efb34ecb64744b8a8824ee68dea))
* tweak acknowledgements text opacity for WCAG contrast requirements ([c2f8611](https://github.com/Simon-Dirks/erfgoedzoeker/commit/c2f861176c6d7c70eaf4616fb2dacc24c93baed2))

## [0.18.0](https://github.com/Simon-Dirks/erfgoedzoeker/compare/erfgoedzoeker-v0.17.0...erfgoedzoeker-v0.18.0) (2026-10-27)


### Features

* configure hasCoordinates facet ([1fc50c0](https://github.com/Simon-Dirks/erfgoedzoeker/commit/1fc50c03b72b7e827c9ab4fd3f3008495cee2a75))
* hide license facet ([df68127](https://github.com/Simon-Dirks/erfgoedzoeker/commit/df68127daac55477111a3793f394ed39ff6c73b8))
* only show nodes with coordinates in map view ([ba778db](https://github.com/Simon-Dirks/erfgoedzoeker/commit/ba778dba32cb4e2f6e6fc1740cd176c4c577cdef))
* support forced (invisible) filters per view ([9271644](https://github.com/Simon-Dirks/erfgoedzoeker/commit/9271644b29c48f6bbbed73ee80584b5f02cf193c))
* support range filters ([4d977a7](https://github.com/Simon-Dirks/erfgoedzoeker/commit/4d977a71bc797673bf94ded03ad32d201f276558))
* update config ([08142f7](https://github.com/Simon-Dirks/erfgoedzoeker/commit/08142f74ebdfe7c75c485bda28859b9984cb745b))
* update GraphQL schema ([a255b82](https://github.com/Simon-Dirks/erfgoedzoeker/commit/a255b82a80d5e4333ef0e4557250475786049930))


### Bug Fixes

* handle hasCoordinates boolean filter ([2dc4d91](https://github.com/Simon-Dirks/erfgoedzoeker/commit/2dc4d91fd0049ee049c5e2224bbdc2b5aa70ec67))
* show text when no results are found exclusively because of filters ([a1aaae6](https://github.com/Simon-Dirks/erfgoedzoeker/commit/a1aaae621e8d17088383c1401c036be4f0210448))

## [0.17.0](https://github.com/Valeros-LD/valeros-NDE/compare/valeros-nde-v0.16.0...valeros-nde-v0.17.0) (2026-09-22)


### Features

* add mock API service ([9ac9007](https://github.com/Valeros-LD/valeros-NDE/commit/9ac900782dddcc73dc165b28c4baf30e331b179e))
* allow switching between GraphQL and REST APIs through the configurator ([bdde14e](https://github.com/Valeros-LD/valeros-NDE/commit/bdde14e7cf30e0027874161c74a5a215fdcb6aa2))
* reorder fields in config schema ([48ca2a3](https://github.com/Valeros-LD/valeros-NDE/commit/48ca2a3ec8c19915fefb1c3686c1454fe16bace9))

## [0.16.0](https://github.com/Valeros-LD/valeros-NDE/compare/valeros-nde-v0.15.0...valeros-nde-v0.16.0) (2026-09-15)


### Features

* remove showArrowIndicator from schema for details page ([d178cef](https://github.com/Valeros-LD/valeros-NDE/commit/d178cefc6e239e547dc797fc27c2cb359d66efbb))
* restructure config schema ([6b1fbc8](https://github.com/Valeros-LD/valeros-NDE/commit/6b1fbc8609a62efd47338fd150b64f5d318b3656))
* update GraphQL person reference fields ([d96e075](https://github.com/Valeros-LD/valeros-NDE/commit/d96e0754383d4323bd2ae1ffc663976659d54110))

## [0.15.0](https://github.com/Valeros-LD/valeros-NDE/compare/valeros-nde-v0.14.0...valeros-nde-v0.15.0) (2026-09-14)


### Features

* add clusters in map view ([51e1eab](https://github.com/Valeros-LD/valeros-NDE/commit/51e1eabc27b26794b38b35904d92f88cd03e9c48))
* add missing label in config ([597cb26](https://github.com/Valeros-LD/valeros-NDE/commit/597cb265e6507afbb0bae9963698ccba9925d055))
* add property for retrieving coordinates in map view ([4262196](https://github.com/Valeros-LD/valeros-NDE/commit/426219650cf506fe8906bd965c51ca57eaa8cb75))
* remove mock geo data warning ([d4cc2e8](https://github.com/Valeros-LD/valeros-NDE/commit/d4cc2e84aca67251a27d7187b84d43bb9027f4ff))
* tweak configurator layout and labels ([2c36dcc](https://github.com/Valeros-LD/valeros-NDE/commit/2c36dcc88c8839ccfe5680a39ef861f511767782))
* update GraphQL schema ([0ca86a9](https://github.com/Valeros-LD/valeros-NDE/commit/0ca86a9ccbe19d6167d0c29815d95ebe78dd1559))
* update GraphQL schema ([58a38f7](https://github.com/Valeros-LD/valeros-NDE/commit/58a38f73a031a095647107c7ba5ed2d0c81ee7a7))
* use link-widget as fallback widget ([6e8715d](https://github.com/Valeros-LD/valeros-NDE/commit/6e8715d9e1f70e49e3201c06ab53812de7831b30))


### Bug Fixes

* fix WCAG issue ([b24d243](https://github.com/Valeros-LD/valeros-NDE/commit/b24d243613064bc8b60748848da782cfe69c904f))
* show coordinates even if not in geo field ([6b9ecc0](https://github.com/Valeros-LD/valeros-NDE/commit/6b9ecc04cbda863c69704ddbdbe9650d18d212a9))

## [0.14.0](https://github.com/Valeros-LD/valeros-NDE/compare/valeros-nde-v0.13.0...valeros-nde-v0.14.0) (2026-09-08)


### Features

* remove config UI experiment ([91e0410](https://github.com/Valeros-LD/valeros-NDE/commit/91e0410182364b8b12542ff17f89b78c8525426a))
