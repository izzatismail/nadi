# Nadi mockups

Status: **the lighter teal (teal2, `#367C80`) is the chosen colour. No mockup is approved yet.** Sample data only. Images are kept on this machine and are not committed.

Shared by Android and iOS, 390 wide (844 high; taller where the image shows a whole scrolling screen). Penpot file ID `f58314f6-2d68-802a-8009-29f5a1de0c9e`.
Tokens and styles: [DESIGN-SYSTEM.md](../DESIGN-SYSTEM.md).

**Some local images are out of date.** The boards below changed in Penpot after the last export. They were not re-exported, because Penpot rendered in a fallback font and no image in a fallback font is saved. Their files and checksums below are the earlier versions. Re-export them after Penpot has been reloaded with the font showing correctly, check the text layout, and update the checksums.

| Page | Changed boards (file names without `-teal2-<theme>.png`) |
|---|---|
| 1 Setup | setup-hide-details-default |
| 2 Today | home-due, home-just-taken, home-later |
| 3 Readings | add-reading-bp, add-reading-bp-confirm, add-reading-glucose-filled, add-reading-pulse-filled, add-reading-weight-filled, edit-reading-default, edit-dose-default, error-save-failed |
| 4 Medicines | add-medicine, add-medicine-error, add-medicine-error-schedule, add-medicine-chosen-days, add-medicine-time-picker, edit-medicine-default |
| 5 Summary | summary-week, summary-month-data |
| 8 Notifications | notifications-hidden-details |
| 9 Large text and dark | home-due-bm-large-text, add-medicine-bm-large-text, add-reading-bp-bm-large-text, home-due (dark), add-reading-glucose-filled (dark), summary-month-data (dark) |

All other images were exported on 2026-12-28 with the chosen font.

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

Bahasa Malaysia text in the large-text images is a draft translation. Those images show the whole scrolling screen at 200% text, except the keyboard image, which shows one screen height with the keyboard open. Keyboards in the images are illustrations of the phone's own keyboard. Two images of the notification kinds are illustrations: the operating system draws the real ones.

### 1 Setup

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/setup-language-default-teal2-light.png` | setup-language | default | light | SET-01, SET-03, SET-15 | `fd42962c-78f9-80dc-8009-2a157013e617` | `add5c61e1d473acbbd3e3025bd3919d74cac25240e19b6f7d3546934e328e599` |
| `mobile/setup-notice-default-teal2-light.png` | setup-notice | default | light | SET-07, SET-07a, SET-12, SET-15 | `fd42962c-78f9-80dc-8009-2a159f3d5649` | `002665ecce8a75503c62d3e6786d25c736d85501ca57b275bb26543cebad80ab` |
| `mobile/setup-name-default-teal2-light.png` | setup-name | default | light | SET-01, US-01 | `fd42962c-78f9-80dc-8009-2a159f5bd429` | `664c9eae2a2c4b22fde6db99ae68a7b0cfd08a748b0588feedea11d2fd12fc7c` |
| `mobile/setup-medicines-empty-teal2-light.png` | setup-medicines | empty | light | SET-01, MED-01 | `fd42962c-78f9-80dc-8009-2a159f762934` | `81745320f808fbebd69dbcb31f584e0db8129c8bfcbda7e599ac13c56272763c` |
| `mobile/setup-medicines-added-teal2-light.png` | setup-medicines | added | light | SET-01, MED-01 | `fd42962c-78f9-80dc-8009-2a159f8e1f0a` | `55aa014ac1b1adfd145205502094ea5e12e163ac52031926aa0c2162d3eff165` |
| `mobile/setup-readings-default-teal2-light.png` | setup-readings | default | light | SET-01, MED-05 | `fd42962c-78f9-80dc-8009-2a159fa93f86` | `2a0f6f229535488267a418d6eddc6271f20d28fbca65c08c4f0d998c2bc6d46e` |
| `mobile/setup-reading-times-default-teal2-light.png` | setup-reading-times | default | light | MED-05a | `fd42962c-78f9-80dc-8009-2a159fc46d4a` | `3fdc3db68d8094077b6767c9655a8d0cc6ac4f78fb71c50e6101ba2833ee3311` |
| `mobile/setup-hide-details-default-teal2-light.png` | setup-hide-details | default | light | SET-01, MED-06 | `857ac8e5-25d5-8007-8009-2a45a54e1fe5` | `6895f1c37b9b9872f626e1dc189d1595cdddcea85b3c9de45a7ef21fc37943a3` |
| `mobile/setup-notification-permission-default-teal2-light.png` | setup-notification-permission | default | light | SET-01, SET-13 | `fd42962c-78f9-80dc-8009-2a159fe4574a` | `b1908c6cd8cf54554e5b8a107616720b4c94e7b8c3b70188e496c46643be64b0` |
| `mobile/setup-test-reminder-sent-teal2-light.png` | setup-test-reminder | sent | light | SET-02 | `fd42962c-78f9-80dc-8009-2a159ff55f91` | `58c0d7b318b5119a411f95babcbe204dce4f62c56841d57aba51ef9786646c43` |
| `mobile/setup-test-reminder-not-seen-teal2-light.png` | setup-test-reminder | not-seen | light | SET-02 | `857ac8e5-25d5-8007-8009-2a45a52ea005` | `20cb40de057cd0757edcca2a01c046315c0bd022256a477da6535fc7c7282bb5` |
| `mobile/setup-done-default-teal2-light.png` | setup-done | default | light | SET-08 | `fd42962c-78f9-80dc-8009-2a15a00e59d8` | `8123d39500cef4856daccd099eba00f42cc5b86082ac187665bace538d741ddf` |

### 2 Today

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/home-empty-teal2-light.png` | home | empty | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15af78a915` | `44c34cfb04e944f9cb988b7af8975d9e7c4fa4dc9c63e1122a1349249193e7ea` |
| `mobile/home-loading-teal2-light.png` | home | loading | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15afa37ccb` | `32a81dba9d0896f1c1497c80cbf707e0c21f503a4f0012a5ad24086ba82d9149` |
| `mobile/home-due-teal2-light.png` | Home (today) | items due | light | SET-06, MED-03, MED-04, MED-05 | `fd42962c-78f9-80dc-8009-2a15afb6bacc` | `af382ecc2c57b8ebdea639cc6b15b5f6bb8619366ed9e74dd881f61c57dae346` |
| `mobile/home-due-two-times-teal2-light.png` | home-due-two-times | two-times | light | SET-06, MED-03 | `fd42962c-78f9-80dc-8009-2a15afdaeca9` | `3ece6374270f97a9fc6b39ac2a137084c802e9da3e32a741b847bf00e21df55a` |
| `mobile/home-partial-teal2-light.png` | home | partial | light | SET-06, MED-04 | `fd42962c-78f9-80dc-8009-2a15b0003180` | `8a98a5e91af6de294f7dac56f93e1628050a7a4cbce33c41c3f841f13f0a689e` |
| `mobile/dose-log-partial-teal2-light.png` | Grouped dose log | one of three taken | light | MED-03, MED-04 | `fd42962c-78f9-80dc-8009-2a15b0227c86` | `e19282b5b16a196db4bc3b1980fa249c9b6dab675b0297e94bba49073feb00da` |
| `mobile/home-all-done-teal2-light.png` | home | all-done | light | SET-06, MED-04 | `fd42962c-78f9-80dc-8009-2a15b039e9f3` | `4871ed486ffce887223fb6615e57e063d3013374e81734d93e99ce6c2c04a79e` |
| `mobile/home-later-teal2-light.png` | home | later | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15b059a8f3` | `7871e03a711bfbe9b4c88ffce82a18e2c8bc5611673f7c102d46c0334873bbd6` |
| `mobile/home-notifications-off-teal2-light.png` | home | notifications-off | light | SET-13 | `fd42962c-78f9-80dc-8009-2a15b076e2ce` | `f999cd386b69f1248eed29e33813864c3d4d7b3d695e6dbeff7147b23cc62c6b` |
| `mobile/home-just-taken-teal2-light.png` | home | just-taken | light | SET-06, MED-04 | `857ac8e5-25d5-8007-8009-2a4458dad1f3` | `96c9cbe9da5d5fd54f619b06348a099e350188fd5038f7a016d36791740f4d53` |
| `mobile/dose-log-just-taken-teal2-light.png` | Grouped dose log | just taken | light | MED-04 | `857ac8e5-25d5-8007-8009-2a4459701011` | `761a0c7c0d9e6c642fa16f7501c54c17f3710fc4b22f86a9e0c15eea4828f8f5` |

### 3 Readings

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/add-reading-choose-teal2-light.png` | add-reading | choose | light | REC-01 | `fd42962c-78f9-80dc-8009-2a15c5711698` | `ceca9f9078c4292b93d3de1cdd7ecbc8ce37b22c747a682aa35d0b29c58d13c5` |
| `mobile/add-reading-bp-teal2-light.png` | Add blood pressure | entry in progress | light | REC-01, REC-02, REC-03, REC-06, REC-08 | `fd42962c-78f9-80dc-8009-2a15c59488b8` | `1a5b2a0392696852b5716143328796cecffec1bced652b82263639254a46881f` |
| `mobile/add-reading-bp-confirm-teal2-light.png` | add-reading-bp | confirm | light | REC-04 | `fd42962c-78f9-80dc-8009-2a15c5b717c5` | `6b09a9e52a5dceef6377c557b23dfd9cfb382f66c7b20068b6d0096ab7afa44f` |
| `mobile/add-reading-glucose-filled-teal2-light.png` | add-reading-glucose | filled | light | REC-01, REC-05, REC-06 | `fd42962c-78f9-80dc-8009-2a15c5dc9c18` | `8195dbcc3d8c1848bfb7d3c0888365e60c6a2aa1be2e312261f0b1226cace05e` |
| `mobile/add-reading-pulse-filled-teal2-light.png` | add-reading-pulse | filled | light | REC-01, REC-06 | `fd42962c-78f9-80dc-8009-2a15c5fd8aaf` | `ab34d6f56f99cf00d480a2e2402f9e4d90e190e5b21bc3eac663b0ca6dafc370` |
| `mobile/add-reading-weight-filled-teal2-light.png` | add-reading-weight | filled | light | REC-01, REC-06 | `fd42962c-78f9-80dc-8009-2a15c61d30bb` | `0ef3b8e510b9b1ec395ae03338db9e8309f4a24e453b6f85cd445eef4002f0e8` |
| `mobile/history-default-teal2-light.png` | history | default | light | REC-07, REC-08, SUM-06 | `fd42962c-78f9-80dc-8009-2a15c63e2ce7` | `3597856d7102fece5e9db0c8a8ff6f1ce2660ebfcc99c2cbdfcbf96933b7467a` |
| `mobile/history-empty-teal2-light.png` | history | empty | light | SUM-06 | `fd42962c-78f9-80dc-8009-2a15c66c2287` | `3a3389c9570bf183db2dc3fdef984d22c53dacfb5d26af753c74995ca46014e1` |
| `mobile/history-deleted-undo-teal2-light.png` | history | deleted-undo | light | DEL-01, DEL-02, DEL-09 | `fd42962c-78f9-80dc-8009-2a15c689b0a2` | `4ae4e90a88887e98fc1f03fd5041b2195da39bdc2499718b2cfb4f89994d03c4` |
| `mobile/edit-reading-default-teal2-light.png` | edit-reading | default | light | REC-08, DEL-01 | `fd42962c-78f9-80dc-8009-2a15c6a868ee` | `b24382dd3149f2b2634a7d9d385c3b88481683125ff5e3b70f51ec11576083cc` |
| `mobile/edit-dose-default-teal2-light.png` | edit-dose | default | light | MED-04, SUM-03a | `fd42962c-78f9-80dc-8009-2a15c6c558f4` | `2a20de982bfdad2cb84ce9b519512d25bd3c7e21573aa13d79fbed40729b6eb3` |
| `mobile/error-save-failed-teal2-light.png` | error-save | failed | light | Proposed | `fd42962c-78f9-80dc-8009-2a15c6d9e644` | `229b705d77cd7b65205344e8e148cc9361da212591e3b11b75f81ca98181afea` |

### 4 Medicines

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/medicines-empty-teal2-light.png` | medicines | empty | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cce17152` | `f3fd382476405ef348059047d3079523f89329f58bdc0b44e9c260815d105933` |
| `mobile/medicines-list-teal2-light.png` | medicines | list | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd08bf7b` | `8679607280e26e8be87c1ca67114b10013d48d69cdbb41d6d11ac878a5e745c7` |
| `mobile/add-medicine-teal2-light.png` | Add medicine | filled | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd24bc1e` | `ba580acf923a730bcef87aed4fadcc3dd881e5ea69412741380f5897e3818fe1` |
| `mobile/add-medicine-error-teal2-light.png` | add-medicine | error | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd41dd28` | `f0eb96098dc152c9da02086c805043ee46a67ecc0753448536ca445aa91ed399` |
| `mobile/add-medicine-chosen-days-teal2-light.png` | add-medicine | chosen-days | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd64ad3c` | `9d40cccd1191ad5fb42dbaa0db61c4d8a003497bd53c6bd02aa643270554109b` |
| `mobile/add-medicine-time-picker-teal2-light.png` | add-medicine | time-picker | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd8b8fe9` | `07205bc769c267f762fc1ccb3c29a9cebe6fb99db5e1efd5ebcc6e63d503668d` |
| `mobile/edit-medicine-default-teal2-light.png` | edit-medicine | default | light | MED-01, US-06, DEL-01 | `fd42962c-78f9-80dc-8009-2a15cdb55111` | `71987e0a2e4778f039da5555236025b680750f0cfed80705e6a05e347166f06f` |
| `mobile/medicines-deleted-undo-teal2-light.png` | medicines | deleted-undo | light | DEL-01, DEL-02, DEL-04 | `fd42962c-78f9-80dc-8009-2a15cde4c748` | `bfce53a8f5650677cd0f45ad0ddc71990c25cb20cb990e8b115a60d0a7ac5a81` |
| `mobile/add-medicine-error-schedule-teal2-light.png` | add-medicine | error-schedule | light | MED-01 | `857ac8e5-25d5-8007-8009-2a4582b83a92` | `020ace92d9a8d39d69bea80d95d457c036e64d0a7e333ffd49234c9939a54ba0` |

### 5 Summary

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/summary-week-teal2-light.png` | Summary (week) | with data, one day without a reading | light | SUM-01, SUM-03, SUM-04, SUM-05, SUM-06, REC-07 | `fd42962c-78f9-80dc-8009-2a15d3948982` | `ab342d79ec328c1d15baa579b3d7f2dc0c4d9daa945e258f40dd109d4f25bb3f` |
| `mobile/summary-month-data-teal2-light.png` | summary-month | data | light | SUM-02, SUM-03, SUM-04, SUM-05, APT-04 | `fd42962c-78f9-80dc-8009-2a15d3d7d546` | `170d589ec2cf1d1a5f721478d6f08573f26001fb30386a9d7be9ab2ca86c31e6` |
| `mobile/summary-empty-teal2-light.png` | summary | empty | light | SUM-01, SUM-02 | `fd42962c-78f9-80dc-8009-2a15d42d2a88` | `2ae164d958a7b704cd7ac9d606fc99dce3e1c1f3e0483bd3c5bf309528fdd8a4` |

### 6 Appointments

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/appointments-empty-teal2-light.png` | appointments | empty | light | APT-01, APT-02 | `fd42962c-78f9-80dc-8009-2a15d59c0820` | `532ff61cd1ca161bb7661844495de24577c692f5ed1c8992999c770843979745` |
| `mobile/appointments-list-teal2-light.png` | appointments | list | light | APT-01, APT-03 | `fd42962c-78f9-80dc-8009-2a15d5c34845` | `0163d506172e1336193b3ab8ee3a2ef678712098a82cf30e8df7aefd735a4b5d` |
| `mobile/add-appointment-filled-teal2-light.png` | add-appointment | filled | light | APT-01 | `fd42962c-78f9-80dc-8009-2a15d5dfbec8` | `0c8d0a1800181861c8b5fc33ed7369ebb79df874feac2cea7b9613c6169c32f3` |
| `mobile/edit-appointment-default-teal2-light.png` | edit-appointment | default | light | APT-01, DEL-01 | `fd42962c-78f9-80dc-8009-2a15d5f40b55` | `2c48fa2d8ceb47a7d328d15789c9f7bd56aaf75a05d664f94a1d124936275452` |
| `mobile/appointment-follow-up-default-teal2-light.png` | appointment-follow-up | default | light | APT-03 | `fd42962c-78f9-80dc-8009-2a15d60d41b4` | `7144317e637106dfd7d793e73c624ad0f41a461bcdba70a2eddc2a9c83a60689` |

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
| `mobile/notifications-full-teal2-light.png` | notifications | full | light | MED-02, MED-03, MED-04, MED-05, MED-07, APT-02, SET-02 | `fd42962c-78f9-80dc-8009-2a15dd9845fe` | `92973b2a7630d001ac336d95c6cbf9727eb47d9ba9083a1a4116538bd4b57b5d` |
| `mobile/notifications-hidden-details-teal2-light.png` | notifications | hidden-details | light | MED-06 | `fd42962c-78f9-80dc-8009-2a15ddc22aca` | `9524af707d7db0a8c4a778dbc0c69685cb6fa89b8eb3143096d62a5c17bb2949` |

### 9 Large text and dark

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/home-due-bm-large-text-teal2-light.png` | home-due-bm-large-text | due | light | SET-03, NFR-03, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e373d468` | `5f04aba2e649345f71a0161648d03cb4c0f193533db84bf08215b719f0e307ef` |
| `mobile/setup-notice-bm-large-text-teal2-light.png` | setup-notice-bm-large-text | default | light | SET-03, SET-07a, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e3a41a76` | `c364b0706c28435c500a1a5a1e2e6263851ecf39b446b8630dd9faad969c5b32` |
| `mobile/add-medicine-bm-large-text-teal2-light.png` | add-medicine-bm-large-text | filled | light | SET-03, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e3b38b7d` | `512ce2264a503e0f5ba33d16a074d2e87d9f9f85ce43c270dea5f7cdd887751f` |
| `mobile/add-reading-bp-bm-large-text-teal2-light.png` | add-reading-bp-bm-large-text | filled | light | SET-03, NFR-04, REC-03 | `fd42962c-78f9-80dc-8009-2a15e3d7fe47` | `76a0bbe95759db4bb04dae8baebc0a7d005bc59b51a105b88a6bc1c5a612ea5e` |
| `mobile/add-reading-bp-bm-large-text-keyboard-teal2-light.png` | add-reading-bp-bm-large-text-keyboard | keyboard open | light | SET-03, NFR-04, REC-03 | `857ac8e5-25d5-8007-8009-2a44ed5e850a` | `0bc67a3d5532b30aaf5d06aa9e3a0482246aacfc565ffd9fcca209381aa12340` |
| `mobile/home-due-teal2-dark.png` | Home (today) | items due | dark | SET-06, MED-03, MED-04, MED-05 | `fd42962c-78f9-80dc-8009-2a15e3fa94b0` | `cc136123ae3731df26cb3d19d18cb37fbb8705ba97dbdc231a95a013c2865214` |
| `mobile/home-notifications-off-teal2-dark.png` | home | notifications-off | dark | SET-13 | `fd42962c-78f9-80dc-8009-2a15e41bda94` | `37645262022864797b47f574dcc50c59949dbd3f5cb74eec56f4bc9716032e24` |
| `mobile/add-reading-glucose-filled-teal2-dark.png` | add-reading-glucose | filled | dark | REC-01, REC-05, REC-06 | `fd42962c-78f9-80dc-8009-2a15e43f0284` | `f525528fbf6ecb26861cd4005b7a8c201e2d747cd6870628965b5341bdec8256` |
| `mobile/summary-month-data-teal2-dark.png` | summary-month | data | dark | SUM-02, SUM-05 | `fd42962c-78f9-80dc-8009-2a15e479a92e` | `0089d8921e27be78a26e869fd7298ba7b5055ec1471a6dcdd7bf6bfaa22387bd` |
| `mobile/settings-default-teal2-dark.png` | settings | default | dark | MED-06, SET-09, DEL-05 | `fd42962c-78f9-80dc-8009-2a15e4d123fe` | `097807ffa1db44705c76b27ae88fda36932335a9a83eb86e17006e523228ba2c` |
