- commit and push changes in panda
- run panda tests in openpilot directory
```
cd ../openpilot
git submodule update --remote panda
scons -c && \
scons -j4 opendbc/ cereal/ && \
cd panda/tests/safety && \
./test.sh
```