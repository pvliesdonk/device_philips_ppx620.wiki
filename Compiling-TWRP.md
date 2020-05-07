# Compiling TWRP for PPX620

Following packages are needed in Ubuntu:

    sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev libgl1-mesa-dev libxml2-utils xsltproc unzip

Create a working directory

    export BUILD=/home/peter/twrp-omni
    mkdir -p $BUILD

Start with initializing a shallow clonee of the minimal TWRP manifest as follows:
    
    cd $BUILD
    repo init --depth=1 -u git://github.com/minimal-manifest-twrp/platform_manifest_twrp_omni.git -b twrp-9.0

Then add this github to the local manifest. Create a new file `$BUILD/.repo/local_manifests/ppx620.xml` with the following contents:

    <?xml version="1.0" encoding="UTF-8"?>
    <manifest>
        <project name="pvliesdonk/device_philips_ppx620" path="device/philips/ppx620" remote="github" revision="master" />
        <remove-project name="android_bootable_recovery"/>
        <project name="pvliesdonk/android_bootable_recovery" path="bootable/recovery"  remote="github" revision="android-9.0"/>
    </manifest>

e.g.

    mkdir -p $BUILD/.repo/local_manifests
    cat <<EOT >> $BUILD/.repo/local_manifests/ppx620.xml
    <?xml version="1.0" encoding="UTF-8"?>
    <manifest>
        <project name="pvliesdonk/device_philips_ppx620" path="device/philips/ppx620" remote="github" revision="master" />
        <remove-project name="android_bootable_recovery"/>
        <project name="pvliesdonk/android_bootable_recovery" path="bootable/recovery"  remote="github" revision="android-9.0"/>
    </manifest>
    EOT

Then to sync up:

    repo sync

Then to build:

    cd $BUILD 
    export ALLOW_MISSING_DEPENDENCIES=true 
    . build/envsetup.sh 
    lunch omni_ppx620-eng 
    make recoveryimage
    
The built recovery image can be found in `$BUILD/out/target/product/ppx620/recovery.img`.