# Nadi mockups

Status: **the lighter teal (teal2, `#367C80`) is the chosen colour. No mockup is approved yet.** Sample data only. Images are kept on this machine and are not committed.

Shared by Android and iOS, 390 wide (844 high; taller where the image shows a whole scrolling screen). Penpot file ID `f58314f6-2d68-802a-8009-29f5a1de0c9e`.
Tokens and styles: [DESIGN-SYSTEM.md](../DESIGN-SYSTEM.md).

All images listed below were exported on 2026-12-28 with the chosen font.

Out of date (the Penpot board was edited after the image was exported; export again):

| File | Board ID | Change |
|---|---|---|
| `mobile/summary-week-teal2-light.png` | `fd42962c-78f9-80dc-8009-2a15d3948982` | "Not recorded" on one line; "All records" fully above the tab bar |
| `mobile/summary-month-data-teal2-light.png` | `fd42962c-78f9-80dc-8009-2a15d3d7d546` | "Medicine doses" and "Glucose" card text aligned with the other cards |
| `mobile/summary-month-data-teal2-dark.png` | `fd42962c-78f9-80dc-8009-2a15e479a92e` | Same as the light image |
| `mobile/add-reading-bp-teal2-light.png` | `fd42962c-78f9-80dc-8009-2a15c59488b8` | Date and time line now 600 weight |
| `mobile/error-save-failed-teal2-light.png` | `fd42962c-78f9-80dc-8009-2a15c6d9e644` | Date and time line now 600 weight |
| `mobile/add-reading-bp-bm-large-text-teal2-light.png` | `fd42962c-78f9-80dc-8009-2a15e3d7fe47` | Date and time line now 600 weight |
| `mobile/add-reading-glucose-filled-teal2-light.png` | `fd42962c-78f9-80dc-8009-2a15c5dc9c18` | Tighter form spacing, so the note field visibly continues behind the Save bar |
| `mobile/add-reading-glucose-filled-teal2-dark.png` | `fd42962c-78f9-80dc-8009-2a15e43f0284` | Same as the light image |

The SHA-256 values in the screen tables are those of the images exported before these edits.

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
| `mobile/setup-hide-details-default-teal2-light.png` | setup-hide-details | default | light | SET-01, MED-06 | `857ac8e5-25d5-8007-8009-2a45a54e1fe5` | `8976ca22d979668d1ef75c827150efccbdc593bbc2670fc0ef155b218e7e1da7` |
| `mobile/setup-notification-permission-default-teal2-light.png` | setup-notification-permission | default | light | SET-01, SET-13 | `fd42962c-78f9-80dc-8009-2a159fe4574a` | `b1908c6cd8cf54554e5b8a107616720b4c94e7b8c3b70188e496c46643be64b0` |
| `mobile/setup-test-reminder-sent-teal2-light.png` | setup-test-reminder | sent | light | SET-02 | `fd42962c-78f9-80dc-8009-2a159ff55f91` | `58c0d7b318b5119a411f95babcbe204dce4f62c56841d57aba51ef9786646c43` |
| `mobile/setup-test-reminder-not-seen-teal2-light.png` | setup-test-reminder | not-seen | light | SET-02 | `857ac8e5-25d5-8007-8009-2a45a52ea005` | `20cb40de057cd0757edcca2a01c046315c0bd022256a477da6535fc7c7282bb5` |
| `mobile/setup-done-default-teal2-light.png` | setup-done | default | light | SET-08 | `fd42962c-78f9-80dc-8009-2a15a00e59d8` | `8123d39500cef4856daccd099eba00f42cc5b86082ac187665bace538d741ddf` |

### 2 Today

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/home-empty-teal2-light.png` | home | empty | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15af78a915` | `44c34cfb04e944f9cb988b7af8975d9e7c4fa4dc9c63e1122a1349249193e7ea` |
| `mobile/home-loading-teal2-light.png` | home | loading | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15afa37ccb` | `32a81dba9d0896f1c1497c80cbf707e0c21f503a4f0012a5ad24086ba82d9149` |
| `mobile/home-due-teal2-light.png` | Home (today) | items due | light | SET-06, MED-03, MED-04, MED-05 | `fd42962c-78f9-80dc-8009-2a15afb6bacc` | `82c5b7ffeca10cc7eec3d3dcd8580db63e1e2f94ecb35becc6299837d4028f4a` |
| `mobile/home-due-two-times-teal2-light.png` | home-due-two-times | two-times | light | SET-06, MED-03 | `fd42962c-78f9-80dc-8009-2a15afdaeca9` | `3ece6374270f97a9fc6b39ac2a137084c802e9da3e32a741b847bf00e21df55a` |
| `mobile/home-partial-teal2-light.png` | home | partial | light | SET-06, MED-04 | `fd42962c-78f9-80dc-8009-2a15b0003180` | `8a98a5e91af6de294f7dac56f93e1628050a7a4cbce33c41c3f841f13f0a689e` |
| `mobile/dose-log-partial-teal2-light.png` | Grouped dose log | one of three taken | light | MED-03, MED-04 | `fd42962c-78f9-80dc-8009-2a15b0227c86` | `e19282b5b16a196db4bc3b1980fa249c9b6dab675b0297e94bba49073feb00da` |
| `mobile/home-all-done-teal2-light.png` | home | all-done | light | SET-06, MED-04 | `fd42962c-78f9-80dc-8009-2a15b039e9f3` | `4871ed486ffce887223fb6615e57e063d3013374e81734d93e99ce6c2c04a79e` |
| `mobile/home-later-teal2-light.png` | home | later | light | SET-06 | `fd42962c-78f9-80dc-8009-2a15b059a8f3` | `28b540d5fedb5b9c8e68766bec7bb03ec4004d02abc6252750e5a58c4b850469` |
| `mobile/home-notifications-off-teal2-light.png` | home | notifications-off | light | SET-13 | `fd42962c-78f9-80dc-8009-2a15b076e2ce` | `f999cd386b69f1248eed29e33813864c3d4d7b3d695e6dbeff7147b23cc62c6b` |
| `mobile/home-just-taken-teal2-light.png` | home | just-taken | light | SET-06, MED-04 | `857ac8e5-25d5-8007-8009-2a4458dad1f3` | `0fe1115ab90ec02d3441bb43006ee1f7c61315959368abd2bba057daab1513f0` |
| `mobile/dose-log-just-taken-teal2-light.png` | Grouped dose log | just taken | light | MED-04 | `857ac8e5-25d5-8007-8009-2a4459701011` | `761a0c7c0d9e6c642fa16f7501c54c17f3710fc4b22f86a9e0c15eea4828f8f5` |

### 3 Readings

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/add-reading-choose-teal2-light.png` | add-reading | choose | light | REC-01 | `fd42962c-78f9-80dc-8009-2a15c5711698` | `ceca9f9078c4292b93d3de1cdd7ecbc8ce37b22c747a682aa35d0b29c58d13c5` |
| `mobile/add-reading-bp-teal2-light.png` | Add blood pressure | entry in progress | light | REC-01, REC-02, REC-03, REC-06, REC-08 | `fd42962c-78f9-80dc-8009-2a15c59488b8` | `15ca6373ed81fc46f45516e42a058da1994e480185492f6622b99c917d1e0515` |
| `mobile/add-reading-bp-confirm-teal2-light.png` | add-reading-bp | confirm | light | REC-04 | `fd42962c-78f9-80dc-8009-2a15c5b717c5` | `18accb0822a2800feaae62d1fa84e056bb0061e9ecc77916041aedf58c3cefb0` |
| `mobile/add-reading-glucose-filled-teal2-light.png` | add-reading-glucose | filled | light | REC-01, REC-05, REC-06 | `fd42962c-78f9-80dc-8009-2a15c5dc9c18` | `2a9839e8f9a6085b073292a0bbafab4b879dfd37b8b1532e72a3a2af60dd99e0` |
| `mobile/add-reading-pulse-filled-teal2-light.png` | add-reading-pulse | filled | light | REC-01, REC-06 | `fd42962c-78f9-80dc-8009-2a15c5fd8aaf` | `4de3d4ce032864cb9d7cb4763627bef2d0f84df34733bf92775c6512329581c8` |
| `mobile/add-reading-weight-filled-teal2-light.png` | add-reading-weight | filled | light | REC-01, REC-06 | `fd42962c-78f9-80dc-8009-2a15c61d30bb` | `26b82453266ca3a9ec78b18567791e2b85459d1a7f1af09446b289a4d4ddce91` |
| `mobile/history-default-teal2-light.png` | history | default | light | REC-07, REC-08, SUM-06 | `fd42962c-78f9-80dc-8009-2a15c63e2ce7` | `3597856d7102fece5e9db0c8a8ff6f1ce2660ebfcc99c2cbdfcbf96933b7467a` |
| `mobile/history-empty-teal2-light.png` | history | empty | light | SUM-06 | `fd42962c-78f9-80dc-8009-2a15c66c2287` | `3a3389c9570bf183db2dc3fdef984d22c53dacfb5d26af753c74995ca46014e1` |
| `mobile/history-deleted-undo-teal2-light.png` | history | deleted-undo | light | DEL-01, DEL-02, DEL-09 | `fd42962c-78f9-80dc-8009-2a15c689b0a2` | `4ae4e90a88887e98fc1f03fd5041b2195da39bdc2499718b2cfb4f89994d03c4` |
| `mobile/edit-reading-default-teal2-light.png` | edit-reading | default | light | REC-08, DEL-01 | `fd42962c-78f9-80dc-8009-2a15c6a868ee` | `64760669f1870c83bb4b2f5e74af7311eb9dc5a699b4cbfbb5389ea5fe5a6cb6` |
| `mobile/edit-dose-default-teal2-light.png` | edit-dose | default | light | MED-04, SUM-03a | `fd42962c-78f9-80dc-8009-2a15c6c558f4` | `e058770a07d0943d3dfdabd626a1f00c705546fb0fa089b6188efe9e6227737b` |
| `mobile/error-save-failed-teal2-light.png` | error-save | failed | light | Proposed | `fd42962c-78f9-80dc-8009-2a15c6d9e644` | `8cd481d584b92eb3765eb5d5f5c7e0eb8d4def7a92cfd24ee274059ed21066df` |

### 4 Medicines

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/medicines-empty-teal2-light.png` | medicines | empty | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cce17152` | `f3fd382476405ef348059047d3079523f89329f58bdc0b44e9c260815d105933` |
| `mobile/medicines-list-teal2-light.png` | medicines | list | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd08bf7b` | `8679607280e26e8be87c1ca67114b10013d48d69cdbb41d6d11ac878a5e745c7` |
| `mobile/add-medicine-teal2-light.png` | Add medicine | filled | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd24bc1e` | `d3804b08d9ebb5b01d0383c61880f0ce5cc292cd51c9622dc9477ede7c60aff8` |
| `mobile/add-medicine-error-teal2-light.png` | add-medicine | error | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd41dd28` | `f85662a6324afd5091e0457d820bcdfcebcb460c58bc7e69e4e9a7bb8be111f8` |
| `mobile/add-medicine-chosen-days-teal2-light.png` | add-medicine | chosen-days | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd64ad3c` | `83f5edfae3d62ce682d5eca993857e95294667770ba6d388e596695775a4a774` |
| `mobile/add-medicine-time-picker-teal2-light.png` | add-medicine | time-picker | light | MED-01 | `fd42962c-78f9-80dc-8009-2a15cd8b8fe9` | `32a19e0062fe81d59fb786fa358ec95f1673124b9f0b563a883b56e4df477915` |
| `mobile/edit-medicine-default-teal2-light.png` | edit-medicine | default | light | MED-01, US-06, DEL-01 | `fd42962c-78f9-80dc-8009-2a15cdb55111` | `cff5c9045e057329ed95c824775d5899d5eb970ebb9226b478ff2ccaf4e8dcd7` |
| `mobile/medicines-deleted-undo-teal2-light.png` | medicines | deleted-undo | light | DEL-01, DEL-02, DEL-04 | `fd42962c-78f9-80dc-8009-2a15cde4c748` | `bfce53a8f5650677cd0f45ad0ddc71990c25cb20cb990e8b115a60d0a7ac5a81` |
| `mobile/add-medicine-error-schedule-teal2-light.png` | add-medicine | error-schedule | light | MED-01 | `857ac8e5-25d5-8007-8009-2a4582b83a92` | `f4f3a58d887534f49a4059f80b90e4320916f9d1223df0b86d2a2953d34cfabd` |

### 5 Summary

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/summary-week-teal2-light.png` | Summary (week) | with data, one day without a reading | light | SUM-01, SUM-03, SUM-04, SUM-05, SUM-06, REC-07 | `fd42962c-78f9-80dc-8009-2a15d3948982` | `38836e963727113280ea6ee1d18eedbb0eadd98ca2905e247ed5481cd6451c27` |
| `mobile/summary-month-data-teal2-light.png` | summary-month | data | light | SUM-02, SUM-03, SUM-04, SUM-05, APT-04 | `fd42962c-78f9-80dc-8009-2a15d3d7d546` | `d6aa84899348f810c29194776115fa5925289c45ebcf8278abdd94f6a7b799fe` |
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
| `mobile/notifications-hidden-details-teal2-light.png` | notifications | hidden-details | light | MED-06 | `fd42962c-78f9-80dc-8009-2a15ddc22aca` | `6ccd5bbcb4b2c965c7f07f9a7b69e075eb4a4f301be70593cf82bd0246d749c1` |

### 9 Large text and dark

| File | Screen | State | Theme | Requirements | Board ID | SHA-256 |
|---|---|---|---|---|---|---|
| `mobile/home-due-bm-large-text-teal2-light.png` | home-due-bm-large-text | due | light | SET-03, NFR-03, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e373d468` | `337c4fc1694357d3ea44670a7f0bc9e8e0c5c950d7b18f7619d99333be4c3074` |
| `mobile/setup-notice-bm-large-text-teal2-light.png` | setup-notice-bm-large-text | default | light | SET-03, SET-07a, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e3a41a76` | `c364b0706c28435c500a1a5a1e2e6263851ecf39b446b8630dd9faad969c5b32` |
| `mobile/add-medicine-bm-large-text-teal2-light.png` | add-medicine-bm-large-text | filled | light | SET-03, NFR-04 | `fd42962c-78f9-80dc-8009-2a15e3b38b7d` | `40599853d046099f12c7228bcedbb9f12931edb6349739624bc3fdadf0e75529` |
| `mobile/add-reading-bp-bm-large-text-teal2-light.png` | add-reading-bp-bm-large-text | filled | light | SET-03, NFR-04, REC-03 | `fd42962c-78f9-80dc-8009-2a15e3d7fe47` | `091a8a2e2380626e298d0052d79b6911cf087e9ec3a503d9a8880048e596839e` |
| `mobile/add-reading-bp-bm-large-text-keyboard-teal2-light.png` | add-reading-bp-bm-large-text-keyboard | keyboard open | light | SET-03, NFR-04, REC-03 | `857ac8e5-25d5-8007-8009-2a44ed5e850a` | `0bc67a3d5532b30aaf5d06aa9e3a0482246aacfc565ffd9fcca209381aa12340` |
| `mobile/home-due-teal2-dark.png` | Home (today) | items due | dark | SET-06, MED-03, MED-04, MED-05 | `fd42962c-78f9-80dc-8009-2a15e3fa94b0` | `9d03f1ad5df736e7929791154193839d81f5aeb6d19ace0104e8fc68e179b748` |
| `mobile/home-notifications-off-teal2-dark.png` | home | notifications-off | dark | SET-13 | `fd42962c-78f9-80dc-8009-2a15e41bda94` | `37645262022864797b47f574dcc50c59949dbd3f5cb74eec56f4bc9716032e24` |
| `mobile/add-reading-glucose-filled-teal2-dark.png` | add-reading-glucose | filled | dark | REC-01, REC-05, REC-06 | `fd42962c-78f9-80dc-8009-2a15e43f0284` | `34a019568a0a5905b201cd7ea330f467340ac9d9f88405fd932dff0344970592` |
| `mobile/summary-month-data-teal2-dark.png` | summary-month | data | dark | SUM-02, SUM-05 | `fd42962c-78f9-80dc-8009-2a15e479a92e` | `1377656c34bd9cb9bdeabf41cd3e1cefa0c3dfa1296b62b51297f1d34484a33e` |
| `mobile/settings-default-teal2-dark.png` | settings | default | dark | MED-06, SET-09, DEL-05 | `fd42962c-78f9-80dc-8009-2a15e4d123fe` | `097807ffa1db44705c76b27ae88fda36932335a9a83eb86e17006e523228ba2c` |
