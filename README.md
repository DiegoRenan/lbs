# lbs: hybrid location for Android (academic project)

Academic project written in Java. It estimates a device position on Android from GPS or, when GPS accuracy is not good enough, from nearby Wi-Fi access points with known coordinates.

## How it works
- `LBSLocation` chooses between the GPS and the Wi-Fi (network) estimate.
- `CalculateRSSI` converts signal strength into distance (Free Space Path Loss) and filters outliers using the deviation from the median, with a hand-written heap sort.
- `Triangulation` computes a 2D position from three access points.
- `BDconnection` stores access points and signal readings in SQLite.

## Status
Source files only, kept as it was written for academic purposes: there is no Android project or build setup, and it is not maintained.
