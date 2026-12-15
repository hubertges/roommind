# Repository Coverage

[Full report](https://htmlpreview.github.io/?https://github.com/hubertges/roommind/blob/python-coverage-comment-action-data/htmlcov/index.html)

| Name                                                               |    Stmts |     Miss |   Cover |   Missing |
|------------------------------------------------------------------- | -------: | -------: | ------: | --------: |
| custom\_components/roommind/\_\_init\_\_.py                        |      210 |      101 |     52% |62, 69-72, 82-83, 86-87, 93-94, 102-103, 106-107, 113-114, 131-134, 140-167, 190-191, 197-235, 240-253, 269-292, 323, 327-331, 337-338, 357-358 |
| custom\_components/roommind/binary\_sensor.py                      |      161 |       14 |     91% |75, 116-121, 242, 251, 287-300 |
| custom\_components/roommind/climate.py                             |      497 |        1 |     99% |       748 |
| custom\_components/roommind/config\_flow.py                        |       11 |       11 |      0% |      3-23 |
| custom\_components/roommind/const.py                               |      327 |        1 |     99% |       623 |
| custom\_components/roommind/control/\_\_init\_\_.py                |        0 |        0 |    100% |           |
| custom\_components/roommind/control/analytics\_simulator.py        |      256 |        2 |     99% |   93, 126 |
| custom\_components/roommind/control/boiler\_model.py               |      199 |        3 |     98% |93, 95, 357 |
| custom\_components/roommind/control/direct\_valve.py               |      237 |        0 |    100% |           |
| custom\_components/roommind/control/humidity\_model.py             |      471 |       25 |     95% |52, 151, 318, 320, 337, 376, 378-380, 386-387, 402-403, 484, 507-513, 597, 625, 808, 843 |
| custom\_components/roommind/control/humidity\_mpc\_controller.py   |      228 |       15 |     93% |80, 84, 86, 88, 271, 281, 304-305, 311, 363, 439-441, 455, 476 |
| custom\_components/roommind/control/humidity\_mpc\_optimizer.py    |      196 |       28 |     86% |88-90, 94-110, 187-190, 250, 328, 350-372 |
| custom\_components/roommind/control/mpc\_controller.py             |     1884 |       46 |     98% |351, 486-487, 493-494, 506-516, 1066-1068, 1280-1281, 1304, 1573, 2495, 2735, 2738, 2858-2860, 2886-2888, 2890-2901, 2930, 3131-3133, 3230-3232, 3259-3261, 3828, 3849, 3984, 3986, 3997, 3999, 4004, 4009, 4031, 4033 |
| custom\_components/roommind/control/mpc\_optimizer.py              |      509 |        2 |     99% |  764, 875 |
| custom\_components/roommind/control/residual\_heat.py              |       61 |        0 |    100% |           |
| custom\_components/roommind/control/solar.py                       |       83 |        1 |     99% |        75 |
| custom\_components/roommind/control/thermal\_model.py              |      586 |        2 |     99% | 553, 1372 |
| custom\_components/roommind/coordinator.py                         |     2389 |      164 |     93% |376-377, 599-600, 681-682, 799-806, 815-819, 828-829, 831-834, 1176, 1247-1248, 1414-1437, 2052-2053, 2063, 2065, 2778, 2850, 2883-2884, 2935, 3154, 3392-3395, 3402-3405, 3458-3459, 3474, 3477-3478, 3480-3483, 3485, 3487, 3660-3666, 3675-3687, 3718, 3758-3782, 3809-3811, 3881-3882, 4013, 4081-4092, 4106-4117, 4121-4149, 4438-4442, 4458, 4495-4496, 4505, 4527, 4535, 4541, 4732, 4737-4742, 4746, 4774, 5007, 5043-5044, 5140-5141, 5160, 5226-5227, 5246-5251, 5268-5269 |
| custom\_components/roommind/deprecation.py                         |       56 |        0 |    100% |           |
| custom\_components/roommind/diagnostics.py                         |      269 |        0 |    100% |           |
| custom\_components/roommind/humidifier.py                          |      180 |       12 |     93% |103-104, 108, 191-193, 293-298 |
| custom\_components/roommind/managers/\_\_init\_\_.py               |        0 |        0 |    100% |           |
| custom\_components/roommind/managers/ac\_coil\_dry\_manager.py     |      250 |        0 |    100% |           |
| custom\_components/roommind/managers/ac\_dry\_manager.py           |      212 |        0 |    100% |           |
| custom\_components/roommind/managers/air\_quality\_manager.py      |      148 |        0 |    100% |           |
| custom\_components/roommind/managers/battery\_manager.py           |      219 |        0 |    100% |           |
| custom\_components/roommind/managers/boost\_limit\_tracker.py      |      144 |        0 |    100% |           |
| custom\_components/roommind/managers/command\_backoff.py           |       53 |        0 |    100% |           |
| custom\_components/roommind/managers/compressor\_group\_manager.py |      326 |        3 |     99% |171, 334, 424 |
| custom\_components/roommind/managers/cover\_manager.py             |      227 |        0 |    100% |           |
| custom\_components/roommind/managers/cover\_orchestrator.py        |      305 |        3 |     99% |223, 698-699 |
| custom\_components/roommind/managers/device\_setpoint\_tracker.py  |      214 |        0 |    100% |           |
| custom\_components/roommind/managers/ekf\_training\_manager.py     |      129 |        5 |     96% |289-297, 324-336 |
| custom\_components/roommind/managers/head\_offset\_tracker.py      |       67 |        2 |     97% |    97, 99 |
| custom\_components/roommind/managers/heat\_plant\_manager.py       |     1194 |      180 |     85% |185, 191-192, 203-206, 218, 223-224, 348, 363, 381, 480, 732, 746, 748, 750, 760, 762-763, 771, 821, 826, 902, 940, 948, 963-975, 990, 1003, 1023, 1033-1035, 1054-1055, 1123, 1139, 1141, 1144, 1146, 1158-1166, 1174, 1177, 1191-1192, 1213-1215, 1221, 1224-1238, 1243-1267, 1274-1283, 1295-1307, 1374, 1379, 1383, 1391-1394, 1421-1422, 1501, 1507-1508, 1524-1525, 1576, 1593-1596, 1613-1615, 1621-1627, 1636-1637, 1671-1678, 1692, 1718-1723, 1730-1732, 1885-1894, 1903, 1909, 2085-2089, 2117, 2120, 2131-2138, 2177, 2179, 2181, 2186-2187, 2200-2201, 2342, 2344, 2375, 2393, 2396-2399, 2514, 2536, 2554 |
| custom\_components/roommind/managers/heat\_source\_orchestrator.py |      126 |        1 |     99% |        69 |
| custom\_components/roommind/managers/humidity\_manager.py          |      120 |        2 |     98% |    40, 42 |
| custom\_components/roommind/managers/mold\_manager.py              |      135 |        0 |    100% |           |
| custom\_components/roommind/managers/price\_manager.py             |       87 |        0 |    100% |           |
| custom\_components/roommind/managers/recent\_temps.py              |       66 |        0 |    100% |           |
| custom\_components/roommind/managers/residual\_heat\_tracker.py    |      202 |        4 |     98% |150, 153, 222-223 |
| custom\_components/roommind/managers/room\_fan\_manager.py         |       56 |        0 |    100% |           |
| custom\_components/roommind/managers/setback\_limit\_tracker.py    |      145 |        1 |     99% |       218 |
| custom\_components/roommind/managers/solar\_sensor\_manager.py     |      291 |        1 |     99% |       360 |
| custom\_components/roommind/managers/valve\_manager.py             |      114 |        3 |     97% |206, 214-215 |
| custom\_components/roommind/managers/weather\_manager.py           |       59 |        0 |    100% |           |
| custom\_components/roommind/managers/window\_manager.py            |       93 |        0 |    100% |           |
| custom\_components/roommind/repairs.py                             |       15 |        0 |    100% |           |
| custom\_components/roommind/sensor.py                              |      257 |       40 |     84% |214, 220, 252-253, 260-263, 353-354, 358-363, 382-386, 390-391, 420, 443, 478, 482, 493, 497-498, 501, 509, 513-547 |
| custom\_components/roommind/services/\_\_init\_\_.py               |        0 |        0 |    100% |           |
| custom\_components/roommind/services/analytics\_service.py         |      278 |       45 |     84% |162-196, 499-517, 705, 719-767 |
| custom\_components/roommind/services/analytics\_stats.py           |      228 |        6 |     97% |80, 109, 117, 159, 219-220 |
| custom\_components/roommind/services/model\_backtest.py            |       77 |        0 |    100% |           |
| custom\_components/roommind/store.py                               |      210 |        8 |     96% |164, 219-220, 224-226, 270, 274 |
| custom\_components/roommind/switch.py                              |      114 |        0 |    100% |           |
| custom\_components/roommind/utils/\_\_init\_\_.py                  |        0 |        0 |    100% |           |
| custom\_components/roommind/utils/area\_utils.py                   |       36 |        0 |    100% |           |
| custom\_components/roommind/utils/device\_utils.py                 |      240 |        0 |    100% |           |
| custom\_components/roommind/utils/history\_store.py                |      273 |        8 |     97% |125, 145-146, 264, 291, 311, 315, 320 |
| custom\_components/roommind/utils/mold\_utils.py                   |       34 |        0 |    100% |           |
| custom\_components/roommind/utils/notification\_utils.py           |      171 |       17 |     90% |   327-353 |
| custom\_components/roommind/utils/presence\_utils.py               |       59 |        0 |    100% |           |
| custom\_components/roommind/utils/price\_utils.py                  |      266 |        6 |     98% |99, 207, 221, 386, 389, 396 |
| custom\_components/roommind/utils/schedule\_utils.py               |      511 |        5 |     99% |584, 589-591, 982 |
| custom\_components/roommind/utils/sensor\_utils.py                 |       29 |        1 |     97% |        25 |
| custom\_components/roommind/utils/temp\_utils.py                   |       26 |        0 |    100% |           |
| custom\_components/roommind/websocket\_api.py                      |      524 |        5 |     99% |447-448, 992, 1412-1417 |
| **TOTAL**                                                          | **17140** |  **774** | **95%** |           |


## Setup coverage badge

Below are examples of the badges you can use in your main branch `README` file.

### Direct image

[![Coverage badge](https://raw.githubusercontent.com/hubertges/roommind/python-coverage-comment-action-data/badge.svg)](https://htmlpreview.github.io/?https://github.com/hubertges/roommind/blob/python-coverage-comment-action-data/htmlcov/index.html)

This is the one to use if your repository is private or if you don't want to customize anything.

### [Shields.io](https://shields.io) Json Endpoint

[![Coverage badge](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/hubertges/roommind/python-coverage-comment-action-data/endpoint.json)](https://htmlpreview.github.io/?https://github.com/hubertges/roommind/blob/python-coverage-comment-action-data/htmlcov/index.html)

Using this one will allow you to [customize](https://shields.io/endpoint) the look of your badge.
It won't work with private repositories. It won't be refreshed more than once per five minutes.

### [Shields.io](https://shields.io) Dynamic Badge

[![Coverage badge](https://img.shields.io/badge/dynamic/json?color=brightgreen&label=coverage&query=%24.message&url=https%3A%2F%2Fraw.githubusercontent.com%2Fhubertges%2Froommind%2Fpython-coverage-comment-action-data%2Fendpoint.json)](https://htmlpreview.github.io/?https://github.com/hubertges/roommind/blob/python-coverage-comment-action-data/htmlcov/index.html)

This one will always be the same color. It won't work for private repos. I'm not even sure why we included it.

## What is that?

This branch is part of the
[python-coverage-comment-action](https://github.com/marketplace/actions/python-coverage-comment)
GitHub Action. All the files in this branch are automatically generated and may be
overwritten at any moment.