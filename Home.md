Welcome to the GRAMSBalloon wiki!

Installation

1. Install ANLNext
https://github.com/odakahirokazu/ANLNext

2. Install hsquicklook
https://github.com/odakahirokazu/HSQuickLook

3. git clone
git clone https://github.com/tsubasatamba/GRAMSBalloon.git

4. Compile and installation

```
cd <path>/GramsBalloon/onboard
mkdir build
cmake ..
make install
```

If you use Mac,
```
cd <path>/GramsBalloon
mkdir build
cmake .. -DGB_MAC=ON
make install
```