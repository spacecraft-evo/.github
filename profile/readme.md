```console
sudo apt install -y git python-is-python3 wget
git clone https://github.com/akhilnarang/scripts; cd scripts; sudo bash setup/android_build_env.sh; cd ..; mkdir Evolution-X; cd Evolution-X
repo init -u https://github.com/Evolution-X/manifest -b cnb --git-lfs
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags

git clone https://github.com/spacecraft-evo/.github -b cnb .repo/local_manifests
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags

wget https://dl.google.com/dl/android/aosp/kodiak-cp4a.261205.008.b2-factory-699c503a.zip
cd device/google/kodiak; ./extract-files.py ../../../kodiak-cp4a.261205.008.b2-factory-699c503a.zip; cd -

. build/envsetup.sh; lunch lineage_kodiak-cp2a-user; m evolution
```
