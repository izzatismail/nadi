# Nadi mockups

Status: **the lighter teal (teal2, `#367C80`) is the chosen colour. No mockup is approved yet.** Sample data only. Images are kept on this machine and are not committed.

Shared by Android and iOS, 390 wide (844 high; taller where the image shows a whole scrolling screen). Penpot file ID `f58314f6-2d68-802a-8009-29f5a1de0c9e`.
Tokens and styles: [DESIGN-SYSTEM.md](../DESIGN-SYSTEM.md).

All images were exported on 2026-12-28 with the chosen font and `space-title-gap`.

## Penpot pages

Screens are laid out in flow order, left to right then top to bottom. The Components page holds the components, colour tokens, text styles and usage notes.

| Page | Page ID |
|---|---|
| Components | `f58314f6-2d68-802a-8009-29f5a1de0c9f` |
| 1 Setup | `fd42962c-78f9-80dc-8009-2a155c7ff9df` |
| 2 Today | `fd42962c-78f9-80dc-8009-2a15ada89671` |
| 3 Readings | `fd42962c-78f9-80dc-8009-2a15c39dbdcc` |
| 4 Medicines | `fd42962c-78f9-80dc-8009-2a15cb4d0a4e` |
| 5 Summary | `fd42962c-78f9-80dc-8009-2a15d23d5bb5` |
| 6 Appointments | `fd42962c-78f9-80dc-8009-2a15d455f27c` |
| 7 Settings | `fd42962c-78f9-80dc-8009-2a15da5c36e3` |
| 8 Notifications | `fd42962c-78f9-80dc-8009-2a15dc636e5c` |
| 9 Large text and dark | `fd42962c-78f9-80dc-8009-2a15e1f427ee` |

## Screens

Bahasa Malaysia text in the large-text images is a draft translation. Those images show the whole scrolling screen at 200% text. Two images of the notification kinds are illustrations: the operating system draws the real ones.

### 1 Setup

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/setup-language-default-teal2-light.png` | setup-language | default | light | SET-01, SET-03, SET-15 | `fd42962c-78f9-80dc-8009-2a157013e617` | `add5c61e1d473acbbd3e3025bd3919d74cac25240e19b6f7d3546934e328e599` |
| `mobile/setup-notice-default-teal2-light.png` | setup-notice | default | light | SET-07, SET-07a, SET-12, SET-15 | `fd42962c-78f9-80dc-8009-2a159f3d5649` | `002665ecce8a75503c62d3e6786d25c736d85501ca57b275bb26543cebad80ab` |
| `mobile/setup-name-default-teal2-light.png` | setup-name | default | light | SET-01, US-01 | `fd42962c-78f9-80dc-8009-2a159f5bd429` | `f21d17f199117f4b2a7d7786e876476f77f6b03b65abaabef072bb2820439b90` |
| `mobile/setup-medicines-empty-teal2-light.png` | setup-medicines | empty | light | SET-01, MED-01 | `fd42962c-78f9-80dc-8009-2a159f762934` | `3856094a703da29cbb28630db4b922f6c1e0bc1d439e56617444baac8c5a3c44` |
| `mobile/setup-medicines-added-teal2-light.png` | setup-medicines | added | light | SET-01, MED-01 | `fd42962c-78f9-80dc-8009-2a159f8e1f0a` | `d2efb4ffa85cfa025a65cdf8fdc429b4a1ca342428565695ecfc0415cc4a89c0` |
| `mobile/setup-readings-default-teal2-light.png` | setup-readings | default | light | SET-01, MED-05 | `fd42962c-78f9-80dc-8009-2a159fa93f86` | `e4cf5d98d00a62e7ebe2fa6cd503e29e3d0cb546943512e18f913f0d10aaeb39` |
| `mobile/setup-reading-times-default-teal2-light.png` | setup-reading-times | default | light | MED-05a | `fd42962c-78f9-80dc-8009-2a159fc46d4a` | `00aafd2f6dc034ad9cb16c143c103a43260288940227d8aa90f98517ce19433f` |
| `mobile/setup-notification-permission-default-teal2-light.png` | setup-notification-permission | default | light | SET-01, SET-13 | `fd42962c-78f9-80dc-8009-2a159fe4574a` | `0ad6c57c40d503f34b8f94f7999799322895d762a0ef0d9139d2842897780fd4` |
| `mobile/setup-test-reminder-sent-teal2-light.png` | setup-test-reminder | sent | light | SET-02 | `fd42962c-78f9-80dc-8009-2a159ff55f91` | `c4a0be57d970cde5114d0e3c2a4fa7b7d8b498f97c1a36e5b1de62bda9fa810e` |
| `mobile/setup-done-default-teal2-light.png` | setup-done | default | light | SET-08 | `fd42962c-78f9-80dc-8009-2a15a00e59d8` | `cb6aa560b9737907298bb0c1dba61d89f2a88a38a6179957d6576d448e201bdd` |

### 2 Today

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/home-empty-teal2-light.png` | home | empty | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15af78a915` | `84612ce312163185d265755b6a33422c533728d86de55788bc32a5bf1d94ab14` |
| `mobile/home-loading-teal2-light.png` | home | loading | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15afa37ccb` | `c46d36e38894a3350721f4f2da7039017c740616d180e8e766942874f79ecb1a` |
| `mobile/home-due-teal2-light.png` | Home (today) | items due | light | SET-06, MED-03, MED-04, MED-05 | `fd42962c-78f9-80dc-8009-2a15afb6bacc` | `d894fa11262f6c6605f82fd825b36fa4cd72970438d9e4c2ffa8698d9bab0440` |
| `mobile/home-due-two-times-teal2-light.png` | home-due-two-times | two-times | light | SET-06, MED-03 | `fd42962c-78f9-80dc-8009-2a15afdaeca9` | `1a541a9ad5bfa52ccfb34d1e08949b2ed2d0c534cbe6bd6ad6e04488dc028d75` |
| `mobile/home-partial-teal2-light.png` | home | partial | light | SET-06, MED-04 | `fd42962c-78f9-80dc-8009-2a15b0003180` | `82f43b8d445fd677a55c590cb7ef9b91db52d065e6e6d1ee544b708130e5ec85` |
| `mobile/dose-log-partial-teal2-light.png` | Grouped dose log | one of three taken | light | MED-03, MED-04 | `fd42962c-78f9-80dc-8009-2a15b0227c86` | `572946884a5eb984a513c616ef2dc9003a8cdafe47315699955fe8f1285a202a` |
| `mobile/home-all-done-teal2-light.png` | home | all-done | light | SET-06, MED-04 | `fd42962c-78f9-80dc-8009-2a15b039e9f3` | `f8b9075946666c4d702437138b25039d090575132eea85799841fe28c54f72b3` |
| `mobile/home-later-teal2-light.png` | home | later | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15b059a8f3` | `4ee855c43db801f5592841c3b8cac6f743fcc9985967155a37bdbba6d44e25ab` |
| `mobile/home-notifications-off-teal2-light.png` | home | notifications-off | light | SET-13 | `fd42962c-78f9-80dc-8009-2a15b076e2ce` | `7143c68bf37cf39ae4e120d34bf2d6fd641bbf4d5e3855dccb64a5dcc3f25a38` |

### 3 Readings

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/add-reading-choose-teal2-light.png` | add-reading | choose | light | REC-01 | `fd42962c-78f9-80dc-8009-2a15c5711698` | `ceca9f9078c4292b93d3de1cdd7ecbc8ce37b22c747a682aa35d0b29c58d13c5` |
| `mobile/add-reading-bp-teal2-light.png` | Add blood pressure | entry in progress | light | REC-01, REC-02, REC-03, REC-06, REC-08 | `fd42962c-78f9-80dc-8009-2a15c59488b8` | `b2f1adf6eb75395d1ddaf2e433b087e61b5bc6609b26f31efd3448dce90b46e8` |
| `mobile/add-reading-bp-confirm-teal2-light.png` | add-reading-bp | confirm | light | REC-04 | `fd42962c-78f9-80dc-8009-2a15c5b717c5` | `5a5d2101092a019f402f05b496205ce2c6f355e5839623ad2bf0a11dfe6983f3` |
| `mobile/add-reading-glucose-filled-teal2-light.png` | add-reading-glucose | filled | light | REC-01, REC-05, REC-06 | `fd42962c-78f9-80dc-8009-2a15c5dc9c18` | `67f0fb364e80576b3b0c2b5c1f0cb1a4cf8cc715c8a054ea77e40a4ded0a06d4` |
| `mobile/add-reading-pulse-filled-teal2-light.png` | add-reading-pulse | filled | light | REC-01, REC-06 | `fd42962c-78f9-80dc-8009-2a15c5fd8aaf` | `84673a711e95032ddb5923a907958bbe00b8e375a9a6f6f2a70d8c393966e2b1` |
| `mobile/add-reading-weight-filled-teal2-light.png` | add-reading-weight | filled | light | REC-01, REC-06 | `fd42962c-78f9-80dc-8009-2a15c61d30bb` | `e42583380f2057e04e2ec6aaf6a62efe83c8d334224a84a0126e08c67f898b2c` |
| `mobile/history-default-teal2-light.png` | history | default | light | REC-07, REC-08, SUM-06 | `fd42962c-78f9-80dc-8009-2a15c63e2ce7` | `3597856d7102fece5e9db0c8a8ff6f1ce2660ebfcc99c2cbdfcbf96933b7467a` |
| `mobile/history-empty-teal2-light.png` | history | empty | light | SUM-06 | `fd42962c-78f9-80dc-8009-2a15c66c2287` | `3a3389c9570bf183db2dc3fdef984d22c53dacfb5d26af753c74995ca46014e1` |
| `mobile/history-deleted-undo-teal2-light.png` | history | deleted-undo | light | DEL-01, DEL-02, DEL-09 | `fd42962c-78f9-80dc-8009-2a15c689b0a2` | `4ae4e90a88887e98fc1f03fd5041b2195da39bdc2499718b2cfb4f89994d03c4` |
| `mobile/edit-reading-default-teal2-light.png` | edit-reading | default | light | REC-08, DEL-01 | `fd42962c-78f9-80dc-8009-2a15c6a868ee` | `b24382dd3149f2b2634a7d9d385c3b88481683125ff5e3b70f51ec11576083cc` |
| `mobile/edit-dose-default-teal2-light.png` | edit-dose | default | light | MED-04, SUM-03a | `fd42962c-78f9-80dc-8009-2a15c6c558f4` | `6a53b595cc8d3bc5f4631e01acfcd178128e4902450e7d15b8464287552589e8` |
| `mobile/error-save-failed-teal2-light.png` | error-save | failed | light | Proposed | `fd42962c-78f9-80dc-8009-2a15c6d9e644` | `4d1856c4cc2c7a1e39033181435249838f4ddb06ac471a5470ef31cd0d615a2d` |

### 4 Medicines

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/medicines-empty-teal2-light.png` | medicines | empty | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cce17152` | `910e2dda75b7240ea7e35d124922f37de40b5e584a3fb9fcdb2dfe921fb644da` |
| `mobile/medicines-list-teal2-light.png` | medicines | list | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd08bf7b` | `55ce4ea0181c6db40ed7905ab1d8d192fb26179a720786808e6f6f2ccbae3f88` |
| `mobile/add-medicine-teal2-light.png` | Add medicine | filled | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd24bc1e` | `ba580acf923a730bcef87aed4fadcc3dd881e5ea69412741380f5897e3818fe1` |
| `mobile/add-medicine-error-teal2-light.png` | add-medicine | error | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd41dd28` | `f0eb96098dc152c9da02086c805043ee46a67ecc0753448536ca445aa91ed399` |
| `mobile/add-medicine-chosen-days-teal2-light.png` | add-medicine | chosen-days | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd64ad3c` | `9d40cccd1191ad5fb42dbaa0db61c4d8a003497bd53c6bd02aa643270554109b` |
| `mobile/add-medicine-time-picker-teal2-light.png` | add-medicine | time-picker | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd8b8fe9` | `07205bc769c267f762fc1ccb3c29a9cebe6fb99db5e1efd5ebcc6e63d503668d` |
| `mobile/edit-medicine-default-teal2-light.png` | edit-medicine | default | light | MED-01, US-06, DEL-01 | `fd42962c-78f9-80dc-8009-2a15cdb55111` | `71987e0a2e4778f039da5555236025b680750f0cfed80705e6a05e347166f06f` |
| `mobile/medicines-deleted-undo-teal2-light.png` | medicines | deleted-undo | light | DEL-01, DEL-02, DEL-04 | `fd42962c-78f9-80dc-8009-2a15cde4c748` | `c92a516e7bba571a29b6f80a995f2815de0cd27087b506986958115659436412` |

### 5 Summary

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/summary-week-teal2-light.png` | Summary (week) | with data, one day without a reading | light | SUM-01, SUM-03, SUM-04, SUM-05, SUM-06, REC-07 | `fd42962c-78f9-80dc-8009-2a15d3948982` | `3aa4c0be4d77a073a65537475b1a2072b2623740546255d812fb161383a89ea5` |
| `mobile/summary-month-data-teal2-light.png` | summary-month | data | light | SUM-02, SUM-03, SUM-04, SUM-05, APT-04 | `fd42962c-78f9-80dc-8009-2a15d3d7d546` | `a379554b4e068165d22a87b74b3f970738820d924d38ac399d3910e260586017` |
| `mobile/summary-empty-teal2-light.png` | summary | empty | light | SUM-01, SUM-02 | `fd42962c-78f9-80dc-8009-2a15d42d2a88` | `115069082e00480c5a06d61b63ca0432ae745b2961edd2d5739f55365aaefb94` |

### 6 Appointments

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/appointments-empty-teal2-light.png` | appointments | empty | light | APT-01, APT-02 | `fd42962c-78f9-80dc-8009-2a15d59c0820` | `4f4f64581ac7b3064ce2115f3b658f7dab9498a6f153efd5e769cf86b8cb00ee` |
| `mobile/appointments-list-teal2-light.png` | appointments | list | light | APT-01, APT-03 | `fd42962c-78f9-80dc-8009-2a15d5c34845` | `a92ed0bdc9726ca878562438d24e0c96cd5122e9e8c1574bd45a4b4eaf3df89e` |
| `mobile/add-appointment-filled-teal2-light.png` | add-appointment | filled | light | APT-01 | `fd42962c-78f9-80dc-8009-2a15d5dfbec8` | `0c8d0a1800181861c8b5fc33ed7369ebb79df874feac2cea7b9613c6169c32f3` |
| `mobile/edit-appointment-default-teal2-light.png` | edit-appointment | default | light | APT-01, DEL-01 | `fd42962c-78f9-80dc-8009-2a15d5f40b55` | `2c48fa2d8ceb47a7d328d15789c9f7bd56aaf75a05d664f94a1d124936275452` |
| `mobile/appointment-follow-up-default-teal2-light.png` | appointment-follow-up | default | light | APT-03 | `fd42962c-78f9-80dc-8009-2a15d60d41b4` | `74d24180f28e7257f8bd8518572334e923238511b2398366904ade19c898edec` |

### 7 Settings

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/settings-default-teal2-light.png` | settings | default | light | MED-06, SET-09, DEL-05 | `fd42962c-78f9-80dc-8009-2a15dbad92b3` | `8456db4bddfd29373190136cfdfae819a400b28db5cdc6e8340812fb8ced5952` |
| `mobile/settings-readings-default-teal2-light.png` | settings-readings | default | light | MED-05, MED-05a | `fd42962c-78f9-80dc-8009-2a15dbdd8a8d` | `8935b494678914066c13e7a42a10aeaa26292ff90166224a3edce0a12919b303` |
| `mobile/about-default-teal2-light.png` | about | default | light | SET-07a, SET-08 | `fd42962c-78f9-80dc-8009-2a15dbfce842` | `8702982e12e8cc89351cd674cc3b51ede16355dfbc1d4ebad7296b5370cd125e` |
| `mobile/privacy-notice-placeholder-teal2-light.png` | privacy-notice | placeholder | light | SET-12 | `fd42962c-78f9-80dc-8009-2a15dc0fe2b3` | `dd4011da629a0fa6142bde8cc03f001bc75e05ec7ad53e04ced0e60169fbfe66` |
| `mobile/feedback-warning-default-teal2-light.png` | feedback-warning | default | light | SET-09 | `fd42962c-78f9-80dc-8009-2a15dc2f170a` | `67c6a762ce4099caa3d5a5d8b1efb92221f98b2427730322c909b17a9bfeb8ea` |
| `mobile/delete-all-confirm-teal2-light.png` | delete-all | confirm | light | DEL-05, DEL-07 | `fd42962c-78f9-80dc-8009-2a15dc4807d0` | `d44d8663a3e3f9f263e7a4806382b12f8858373199ca23e8e89a210cb6a0f0dc` |

### 8 Notifications

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/notifications-full-teal2-light.png` | notifications | full | light | MED-02, MED-03, MED-04, MED-05, MED-07, APT-02, SET-02 | `fd42962c-78f9-80dc-8009-2a15dd9845fe` | `9078b21ed41b49e198248ed1391041efed5a51ba9ef1c9151d2fda66f5e90241` |
| `mobile/notifications-hidden-details-teal2-light.png` | notifications | hidden-details | light | MED-06 | `fd42962c-78f9-80dc-8009-2a15ddc22aca` | `fb667ac376af1849c5e4fbb22539c7425970150137072ed38e5dba2aec2caa20` |

### 9 Large text and dark

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/home-due-bm-large-text-teal2-light.png` | home-due-bm-large-text | due | light | SET-03, NFR-03, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e373d468` | `47756e9a17927c295faa22b0d25c850daedb84d83168c5fe108650b431d9e68b` |
| `mobile/setup-notice-bm-large-text-teal2-light.png` | setup-notice-bm-large-text | default | light | SET-03, SET-07a, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e3a41a76` | `370c931d233b1e0a79c13c905c85299336307fb5dd33d3fdb3038f0a917525f0` |
| `mobile/add-medicine-bm-large-text-teal2-light.png` | add-medicine-bm-large-text | filled | light | SET-03, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e3b38b7d` | `512ce2264a503e0f5ba33d16a074d2e87d9f9f85ce43c270dea5f7cdd887751f` |
| `mobile/add-reading-bp-bm-large-text-teal2-light.png` | add-reading-bp-bm-large-text | filled | light | SET-03, NFR-04, REC-03 | `fd42962c-78f9-80dc-8009-2a15e3d7fe47` | `635b15db247af7908814467adb7dad9c6847a909bdfc7579bc93d3bcb742d016` |
| `mobile/home-due-teal2-dark.png` | Home (today) | items due | dark | SET-06, MED-03, MED-04, MED-05 | `fd42962c-78f9-80dc-8009-2a15e3fa94b0` | `1771149d06d1741b61cdf528696a3431064f8db5546672e01bddd54d8a3deb75` |
| `mobile/home-notifications-off-teal2-dark.png` | home | notifications-off | dark | SET-13 | `fd42962c-78f9-80dc-8009-2a15e41bda94` | `5614e11cefad9b1aa3d0ced8e00f7853bae3df2dcf0dfd6b7c502e5b437357bf` |
| `mobile/add-reading-glucose-filled-teal2-dark.png` | add-reading-glucose | filled | dark | REC-01, REC-05, REC-06 | `fd42962c-78f9-80dc-8009-2a15e43f0284` | `5ab6f0bab90a14e25d0ba0825e4db14f20230d0d8bc4e269b9af4146e1b7de36` |
| `mobile/summary-month-data-teal2-dark.png` | summary-month | data | dark | SUM-02, SUM-05 | `fd42962c-78f9-80dc-8009-2a15e479a92e` | `2233c5e01667bfb34ecccfd6d7d7d382a335d41c2a7345326954e7e59689395d` |
| `mobile/settings-default-teal2-dark.png` | settings | default | dark | MED-06, SET-09, DEL-05 | `fd42962c-78f9-80dc-8009-2a15e4d123fe` | `87b25d9d74c95222560406d3b9251d29f3f2b8e78fba95d84ad856856db6b8fa` |
