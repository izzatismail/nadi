# Nadi mockups

Status: **the lighter teal (teal2, `#367C80`) is the chosen colour. No mockup is approved yet.** Sample data only. Images are kept on this machine and are not committed.

Shared by Android and iOS, 390 wide (844 high; taller where the image shows a whole scrolling screen). Penpot file ID `f58314f6-2d68-802a-8009-29f5a1de0c9e`.
Tokens and styles: [DESIGN-SYSTEM.md](../DESIGN-SYSTEM.md).

**Re-export pending:** the Penpot file now has `space-title-gap` on 56 screens, but their images below still show the older spacing.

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
| `mobile/setup-notice-default-teal2-light.png` | setup-notice | default | light | SET-07, SET-07a, SET-12, SET-15 | `fd42962c-78f9-80dc-8009-2a159f3d5649` | `6b9dad5514f238f6e4cd8ef16c5d39b545f98f20b0bfb6ae0497fe157c139386` |
| `mobile/setup-name-default-teal2-light.png` | setup-name | default | light | SET-01, US-01 | `fd42962c-78f9-80dc-8009-2a159f5bd429` | `87167260afae1fca623bd6411f61eff033a024e720e310971ef850d455c848bc` |
| `mobile/setup-medicines-empty-teal2-light.png` | setup-medicines | empty | light | SET-01, MED-01 | `fd42962c-78f9-80dc-8009-2a159f762934` | `3856094a703da29cbb28630db4b922f6c1e0bc1d439e56617444baac8c5a3c44` |
| `mobile/setup-medicines-added-teal2-light.png` | setup-medicines | added | light | SET-01, MED-01 | `fd42962c-78f9-80dc-8009-2a159f8e1f0a` | `4dfc0b65810d89b1f1afc0c981f3538bf04df42c6e25ca6b18ffe1f3e59fba6b` |
| `mobile/setup-readings-default-teal2-light.png` | setup-readings | default | light | SET-01, MED-05 | `fd42962c-78f9-80dc-8009-2a159fa93f86` | `3e50760f5c0c6d31f56052e2296c6320f77555fe9b90c93ff4e6a88769ef5534` |
| `mobile/setup-reading-times-default-teal2-light.png` | setup-reading-times | default | light | MED-05a | `fd42962c-78f9-80dc-8009-2a159fc46d4a` | `3df65651befd521ada58dad51b26542a7f2d5ccfcffec286927da64b9092cae7` |
| `mobile/setup-notification-permission-default-teal2-light.png` | setup-notification-permission | default | light | SET-01, SET-13 | `fd42962c-78f9-80dc-8009-2a159fe4574a` | `0ad6c57c40d503f34b8f94f7999799322895d762a0ef0d9139d2842897780fd4` |
| `mobile/setup-test-reminder-sent-teal2-light.png` | setup-test-reminder | sent | light | SET-02 | `fd42962c-78f9-80dc-8009-2a159ff55f91` | `c4a0be57d970cde5114d0e3c2a4fa7b7d8b498f97c1a36e5b1de62bda9fa810e` |
| `mobile/setup-done-default-teal2-light.png` | setup-done | default | light | SET-08 | `fd42962c-78f9-80dc-8009-2a15a00e59d8` | `b4443068ce8ba448518ca336213848044dfdb4c85e1c83ab4e64dddb2c253ecb` |

### 2 Today

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/home-empty-teal2-light.png` | home | empty | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15af78a915` | `84612ce312163185d265755b6a33422c533728d86de55788bc32a5bf1d94ab14` |
| `mobile/home-loading-teal2-light.png` | home | loading | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15afa37ccb` | `c46d36e38894a3350721f4f2da7039017c740616d180e8e766942874f79ecb1a` |
| `mobile/home-due-teal2-light.png` | Home (today) | items due | light | SET-06, MED-03, MED-04, MED-05 | `fd42962c-78f9-80dc-8009-2a15afb6bacc` | `15b3bc616ba6fd6c6deb48a708ba4142f3e4cf211bdb29e09bde09662abd4a12` |
| `mobile/home-due-two-times-teal2-light.png` | home-due-two-times | two-times | light | SET-06, MED-03 | `fd42962c-78f9-80dc-8009-2a15afdaeca9` | `036d505e20169f87e84136b471723339ef3edf5f49c7743cb985d3f7cbaa9dd6` |
| `mobile/home-partial-teal2-light.png` | home | partial | light | SET-06, MED-04 | `fd42962c-78f9-80dc-8009-2a15b0003180` | `59cbcf2b42690abf35236e4d261e81241de7132417d2147e826ba0bef2b359b7` |
| `mobile/dose-log-partial-teal2-light.png` | Grouped dose log | one of three taken | light | MED-03, MED-04 | `fd42962c-78f9-80dc-8009-2a15b0227c86` | `5b9483e3cab4bfbe945c746164996eaa65027f20fb28e819803a1e5b6f6d0e45` |
| `mobile/home-all-done-teal2-light.png` | home | all-done | light | SET-06, MED-04 | `fd42962c-78f9-80dc-8009-2a15b039e9f3` | `a5661dbefdc4e5f79187797951af6f1c552473378e92346ab164853d6a2f64b6` |
| `mobile/home-later-teal2-light.png` | home | later | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15b059a8f3` | `fb3fa8dd94e9e7559a67cc3a5ef26ce53b2f7d45b2001d8d769dba19f2836414` |
| `mobile/home-notifications-off-teal2-light.png` | home | notifications-off | light | SET-13 | `fd42962c-78f9-80dc-8009-2a15b076e2ce` | `2e65f121ef0f432d900fe74a2ea9aa077b0f2a4392798497ee96d8684f344d91` |

### 3 Readings

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/add-reading-choose-teal2-light.png` | add-reading | choose | light | REC-01 | `fd42962c-78f9-80dc-8009-2a15c5711698` | `5fadcc698d24bdaeb83a49dd40bdf60d6104f0c69ac785c95281eb761c11d654` |
| `mobile/add-reading-bp-teal2-light.png` | Add blood pressure | entry in progress | light | REC-01, REC-02, REC-03, REC-06, REC-08 | `fd42962c-78f9-80dc-8009-2a15c59488b8` | `4782e4e18168b1a40e5d2b81b8ddd0dcb16d26f102038c39a80d6f25e031371c` |
| `mobile/add-reading-bp-confirm-teal2-light.png` | add-reading-bp | confirm | light | REC-04 | `fd42962c-78f9-80dc-8009-2a15c5b717c5` | `f6700529aba4b369bf189249d0a081b1a92f60771748d7f01100252d89d05240` |
| `mobile/add-reading-glucose-filled-teal2-light.png` | add-reading-glucose | filled | light | REC-01, REC-05, REC-06 | `fd42962c-78f9-80dc-8009-2a15c5dc9c18` | `6416c627bdf2e2bee574a4baa52414f9133e740e80a47a14b9c7ede782ed568b` |
| `mobile/add-reading-pulse-filled-teal2-light.png` | add-reading-pulse | filled | light | REC-01, REC-06 | `fd42962c-78f9-80dc-8009-2a15c5fd8aaf` | `ba1f2a2d35c06d96284a306b3c55424d7041cb3430c0ce4f31540880c3a2c51d` |
| `mobile/add-reading-weight-filled-teal2-light.png` | add-reading-weight | filled | light | REC-01, REC-06 | `fd42962c-78f9-80dc-8009-2a15c61d30bb` | `1b85adeff05ea7380c874e5037f73130bf3f957a5fa442b354e5e72e95ba5eba` |
| `mobile/history-default-teal2-light.png` | history | default | light | REC-07, REC-08, SUM-06 | `fd42962c-78f9-80dc-8009-2a15c63e2ce7` | `83fc3882c0ad32b0e73b53853f71f46de5ed67962379c301735013371b360caf` |
| `mobile/history-empty-teal2-light.png` | history | empty | light | SUM-06 | `fd42962c-78f9-80dc-8009-2a15c66c2287` | `2d83ee014cfbaaecfb8fcd69d4468934cfd821a39cff767ff54cc22ab2775b42` |
| `mobile/history-deleted-undo-teal2-light.png` | history | deleted-undo | light | DEL-01, DEL-02, DEL-09 | `fd42962c-78f9-80dc-8009-2a15c689b0a2` | `270efa0eb46429670491b371ad4f4d2ebe677406f37144bdf32b006e77fd0d5d` |
| `mobile/edit-reading-default-teal2-light.png` | edit-reading | default | light | REC-08, DEL-01 | `fd42962c-78f9-80dc-8009-2a15c6a868ee` | `f6fb0a677d660e362ac0589ab1a1f0c83f02ef9bd3228f9db3ca853171f2498c` |
| `mobile/edit-dose-default-teal2-light.png` | edit-dose | default | light | MED-04, SUM-03a | `fd42962c-78f9-80dc-8009-2a15c6c558f4` | `7ca267bbfa9bc12ab8f3d5e07ea3a7bc9e37ed2464123f5679b642c70ef2664f` |
| `mobile/error-save-failed-teal2-light.png` | error-save | failed | light | Proposed | `fd42962c-78f9-80dc-8009-2a15c6d9e644` | `5ea968192df9a5824decce8fa9f02e41d3ffbfa77c3cc9e062145247917e73bd` |

### 4 Medicines

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/medicines-empty-teal2-light.png` | medicines | empty | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cce17152` | `910e2dda75b7240ea7e35d124922f37de40b5e584a3fb9fcdb2dfe921fb644da` |
| `mobile/medicines-list-teal2-light.png` | medicines | list | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd08bf7b` | `093aac0378bb1fbfd5db7fa640d447b0f125098f43fcd70e12c1e0d48f0883e5` |
| `mobile/add-medicine-teal2-light.png` | Add medicine | filled | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd24bc1e` | `80042a98376e3e6e58fe52dc7a964f73f03126b71dd3db25d86e6e66030d2fba` |
| `mobile/add-medicine-error-teal2-light.png` | add-medicine | error | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd41dd28` | `caa464b36f4df07c763f2d9c3e2ccc2933bec630a8faaadb106fa444035da010` |
| `mobile/add-medicine-chosen-days-teal2-light.png` | add-medicine | chosen-days | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd64ad3c` | `c842efefc5a1637237f714bc05fe95fa0102d6402779ca8962618e83443cbc9a` |
| `mobile/add-medicine-time-picker-teal2-light.png` | add-medicine | time-picker | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd8b8fe9` | `9a5fb60eb72ea1699e0a53d61eeecb9ce8c395364320d63f52685ef7cbd9bd55` |
| `mobile/edit-medicine-default-teal2-light.png` | edit-medicine | default | light | MED-01, US-06, DEL-01 | `fd42962c-78f9-80dc-8009-2a15cdb55111` | `fe1ad9778d6b24c23e3d6d6b8d72fca78ea816f16b61ef97f77a490716b821b4` |
| `mobile/medicines-deleted-undo-teal2-light.png` | medicines | deleted-undo | light | DEL-01, DEL-02, DEL-04 | `fd42962c-78f9-80dc-8009-2a15cde4c748` | `b1a7742fc714299cd2c3220b10f6a4b626581287a413fffe275b561d27041240` |

### 5 Summary

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/summary-week-teal2-light.png` | Summary (week) | with data, one day without a reading | light | SUM-01, SUM-03, SUM-04, SUM-05, SUM-06, REC-07 | `fd42962c-78f9-80dc-8009-2a15d3948982` | `3f0424eb20b2efa770e54407fafbac9273963971c75fb14a431b0c78ffc06461` |
| `mobile/summary-month-data-teal2-light.png` | summary-month | data | light | SUM-02, SUM-03, SUM-04, SUM-05, APT-04 | `fd42962c-78f9-80dc-8009-2a15d3d7d546` | `27ca11718a38a7f318fe65f375b90e94d3a44c7c52f74b1f5aaaab7ffad8f756` |
| `mobile/summary-empty-teal2-light.png` | summary | empty | light | SUM-01, SUM-02 | `fd42962c-78f9-80dc-8009-2a15d42d2a88` | `e37793b8d32677b7009f12b90c2c035f8f867d1da3a5454f8b22e58604183d33` |

### 6 Appointments

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/appointments-empty-teal2-light.png` | appointments | empty | light | APT-01, APT-02 | `fd42962c-78f9-80dc-8009-2a15d59c0820` | `4f4f64581ac7b3064ce2115f3b658f7dab9498a6f153efd5e769cf86b8cb00ee` |
| `mobile/appointments-list-teal2-light.png` | appointments | list | light | APT-01, APT-03 | `fd42962c-78f9-80dc-8009-2a15d5c34845` | `768fdf496935115b2ba375f72d3ef7ca18abffee4132a4fa572799e33e96c224` |
| `mobile/add-appointment-filled-teal2-light.png` | add-appointment | filled | light | APT-01 | `fd42962c-78f9-80dc-8009-2a15d5dfbec8` | `16ca84726df7a0850e3b54d79ef3f47ca690553161f146fdbefa1883fb01d214` |
| `mobile/edit-appointment-default-teal2-light.png` | edit-appointment | default | light | APT-01, DEL-01 | `fd42962c-78f9-80dc-8009-2a15d5f40b55` | `f855a3e6fcf34e6dd73d94218d848929c0da4ca5b1a05cd9258197801dc289e9` |
| `mobile/appointment-follow-up-default-teal2-light.png` | appointment-follow-up | default | light | APT-03 | `fd42962c-78f9-80dc-8009-2a15d60d41b4` | `e87f9dfee897113020f7af4607cb6240aaf48fbf40244eeece9dd3b3e5b8e6cd` |

### 7 Settings

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/settings-default-teal2-light.png` | settings | default | light | MED-06, SET-09, DEL-05 | `fd42962c-78f9-80dc-8009-2a15dbad92b3` | `76c07c53b9ec1bf31c0a859674faf7d49f9d3eae9c1364d0d7c6394fb8ba6854` |
| `mobile/settings-readings-default-teal2-light.png` | settings-readings | default | light | MED-05, MED-05a | `fd42962c-78f9-80dc-8009-2a15dbdd8a8d` | `5e6967d67f22d915cabca54daf0b05f279ade143753ce82dd033d38441b89173` |
| `mobile/about-default-teal2-light.png` | about | default | light | SET-07a, SET-08 | `fd42962c-78f9-80dc-8009-2a15dbfce842` | `eb4075882a990fdc97645e1cca25ab2f7edc3c061efb47d4984befea8dbb9671` |
| `mobile/privacy-notice-placeholder-teal2-light.png` | privacy-notice | placeholder | light | SET-12 | `fd42962c-78f9-80dc-8009-2a15dc0fe2b3` | `de767765389b1875669cc2d1f1892d921cfc598b157248ecc23bcb1643fb68ba` |
| `mobile/feedback-warning-default-teal2-light.png` | feedback-warning | default | light | SET-09 | `fd42962c-78f9-80dc-8009-2a15dc2f170a` | `c9b6f6d3e7c056cb374de95e49c293ca725f49f9e3bf9e66c339e76f2fed1b56` |
| `mobile/delete-all-confirm-teal2-light.png` | delete-all | confirm | light | DEL-05, DEL-07 | `fd42962c-78f9-80dc-8009-2a15dc4807d0` | `2973d77f48d7cac62a3ca79234c59a031a8c7923f361f0c86f9c5e91642e3fc1` |

### 8 Notifications

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/notifications-full-teal2-light.png` | notifications | full | light | MED-02, MED-03, MED-04, MED-05, MED-07, APT-02, SET-02 | `fd42962c-78f9-80dc-8009-2a15dd9845fe` | `cbac514768c7dd6d84bd3ea5bbc1b9f033916e3e9755610ef58de7b398072358` |
| `mobile/notifications-hidden-details-teal2-light.png` | notifications | hidden-details | light | MED-06 | `fd42962c-78f9-80dc-8009-2a15ddc22aca` | `7f317123541607da5d34ccd123281bdf701216d8852d3df9bfd4222533dcb163` |

### 9 Large text and dark

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/home-due-bm-large-text-teal2-light.png` | home-due-bm-large-text | due | light | SET-03, NFR-03, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e373d468` | `4283cf555bcec329180b63e153ee53a2c2f1705666402a820bd755925f3a05de` |
| `mobile/setup-notice-bm-large-text-teal2-light.png` | setup-notice-bm-large-text | default | light | SET-03, SET-07a, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e3a41a76` | `9721a6ec363b73c95fdac594c8d94ef2bdf26869d74d728ce1d09240c32fe726` |
| `mobile/add-medicine-bm-large-text-teal2-light.png` | add-medicine-bm-large-text | filled | light | SET-03, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e3b38b7d` | `b7bd645d6d6fbbfa00dd044ac6bb59e039903dbd8cf4397fa24ab042c0908814` |
| `mobile/add-reading-bp-bm-large-text-teal2-light.png` | add-reading-bp-bm-large-text | filled | light | SET-03, NFR-04, REC-03 | `fd42962c-78f9-80dc-8009-2a15e3d7fe47` | `ab797b341e8e56dc70e1b9ded68316990100847cf3cc1a8abcfc9c4f2f613824` |
| `mobile/home-due-teal2-dark.png` | Home (today) | items due | dark | SET-06, MED-03, MED-04, MED-05 | `fd42962c-78f9-80dc-8009-2a15e3fa94b0` | `3e1f74ea49b4af9e4c7042ee7e0c78d3253e6d58d1af4cd81cdea8e958f5157a` |
| `mobile/home-notifications-off-teal2-dark.png` | home | notifications-off | dark | SET-13 | `fd42962c-78f9-80dc-8009-2a15e41bda94` | `12cfaed6adddfa7329109cc4a323a38a134c221d7d9282206837eee645c16fb6` |
| `mobile/add-reading-glucose-filled-teal2-dark.png` | add-reading-glucose | filled | dark | REC-01, REC-05, REC-06 | `fd42962c-78f9-80dc-8009-2a15e43f0284` | `bb64853313510ac8d6c4b066cc2bb64e10b44a26f7d2b70d14cfb8c90a9029da` |
| `mobile/summary-month-data-teal2-dark.png` | summary-month | data | dark | SUM-02, SUM-05 | `fd42962c-78f9-80dc-8009-2a15e479a92e` | `0003f648c0b2b237ac8ddf45d293454cd4c5eb2c9260cf7dba6430b4a2cf6422` |
| `mobile/settings-default-teal2-dark.png` | settings | default | dark | MED-06, SET-09, DEL-05 | `fd42962c-78f9-80dc-8009-2a15e4d123fe` | `b3fdf726b25064cc9feb098492fca71efbca15487d77704fd5eedec3d6bccca8` |
