Some of the Android libraries are not at the maven repo, so you need to have the [Android Maven SDK Deployer](https://github.com/mosabua/maven-android-sdk-deployer) installed and configured. You can read at the Android Maven SDK Deployer GitHub in depth install guide.

Before you run the SDK Deployer, you should have installed ALL PACKAGES in the Android SDK.  Once that has finished, you may run the following.

    git clone https://github.com/mosabua/maven-android-sdk-deployer.git
    cd maven-android-sdk-deployer\platforms\android-19
    mvn clean install
    cd ..\..\extras\compatibility-v4
    mvn clean install -Dextras.compatibility.v4.groupid=com.android.support \
            -Dextras.compatibility.v4.artifactid=support-v4

Now Maven will have android-19 and support-v4 as dependencies in local m2 repo.

##### Install ADAL with mvn cmd

You can clone and install from cmd line. This requires to setup Maven Android environment:

    git clone https://github.com/MSOpenTech/azure-activedirectory-library-for-android.git
    cd azure-activedirectory-library-for-android
    mvn clean install