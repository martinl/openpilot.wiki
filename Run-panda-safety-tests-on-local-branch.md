- commit and push changes to panda
- update panda submodule and run panda tests under openpilot directory
```
cd ../openpilot
pipenv shell
export PYTHONPATH=$PWD
git submodule update --remote panda
echo "copying local replay routes for panda safety_replay"
cp local_routes/*.bz2 panda/tests/safety_replay/
echo "running panda safety unittests" && \
scons -c && \
scons -j4 opendbc/ cereal/ && \
cd panda/tests/safety && \
./test.sh && \
echo "running panda safety replay" && \
cd ../safety_replay && \
./test_safety_replay.py
```