# Conversion between QGC WP 110 points and inav

| QGC WP 110 Type | QGC numeric value | inav WP |
| --------------- | ----------------- | ------- |
| WAYPOINT | 16 | WAYPOINT |
| WAYPOINT (with hold time) | 16| POSHOLD_TIME |
| Loiter Time | 19 | POSHOLD_TIME |
| Jump to index | 177 | JUMP |
| Return to launch | 20 | RTH |
| Land | 21 | LAND |

Conversion will fail for any other QGC WP 110 WP types.
