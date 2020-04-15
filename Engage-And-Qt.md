# Using Engage With Qt
If you're familiar with the [Qt](https://qt.io) framework you know that developing GUI and non-GUI cross-platform C++ (and other language) applications is a walk in the park.  In this article we're going to explore building a super-teeny, minimal GUI application that incorporates the Engage Engine to provides a simple Push-To-Talk user interface.

>WARNING: Any C++ programmer worth their salt is going to look at this code and feel their OCD rising.  If this is you and you feel your health and well-being may be impacted, please stop reading this article right now!

# What We'll Build
This is it - a simple little window with one button on it that, when pressed, will transmit to a group and, when released, ends transmission.

![image](res/qt/qt001.png)

Note that for our demo purposes ...
- ... we're not going to do any error-checking.
- ... we're not going to worry about multi-threading, race conditions, Engage event hooks, or anything else.  We just want something super-simple to demonstrate using Engage from a Qt GUI application.

# What You'll Need
- Qt loves C++ and so does Engage.  You're going to need your favorite version of Qt (we recommend the latest version), including Qr Creator and any other goodies needed for C++ UI development for the platforms you want to target.
- You'll obviously need the Engage Engine library for target platform(s) as well as the *EngageInterface.h* header file.  Best is to get this by cloning our [public Github repository](https://github.com/rallytac/pub).

Engage needs a few configuration goodies here.  This includes a [certificate store](Engage-Security.md), and JSON configurations for the Engine policy, user identity, and group configuration.

#### Certificate Store
In the policy JSON below you'll see references to a certificate and private key.  You're going to need a certificate store that contains these elements.  You can find a suitable certificate store in the ***certificates*** directory of the public repository.

#### Policy JSON
The tiniest policy that we need for Engage to be happy is one that specifies X.509 certificate information.  Without this basic piece of configuration, the Engine will simply abort (we're pretty serious about security around here).  So, our super-minimal policy is as follows:

****qt_engine_policy.json****
```javascript
{
    "security":{
        "certificate":{
            "certificate":"@certstore://rtsFactoryDefaultEngage",   // This comes from the certificate store
            "key":"@certstore://rtsFactoryDefaultEngage"            // This also comes from the certificate store
        }
    }
}
```

#### Identity JSON
When we transmit (and also for purposes of system presence) we're going to want to identify our user.  We'll need a little bit of JSON for this.

****qt_identity.json****
```javascript
{
    "userId":"qtuser@example.com",
    "displayName":"Qt Test User",
    "alias":"QTUSER"
}
```

#### Group Configuration JSON
The real meat here is the JSON that describes the group/channel we'll be using in our demo.  We're going to define a group named "**Qt Alpha***" that runs solely on IP multicast, is encrypted, and uses the Opus codec.  Here's the configuration..When we transmit (and also for purposes of system presence) we're going to want to identify our user.  We'll need a little bit of JSON for this.

****qt_alpha.json****
```javascript
{
    "type":1,                                           // This is an audio group
    "id":"{91d1471f-c3b1-459f-8c5f-d84888865dd4}",      // Remember this identifier - you'll see it in the C++ code
    "name":"Qt Alpha",                      
    "cryptoPassword":"AABBCCAABBCCAABBCCAABBCCAABBCCAABBCCAABBCCAABBCCAABBCCAABBCCAABB",
    "rx":{
        "address":"239.42.42.77",
        "port":23000
    },
    "tx":{
        "address":"239.42.42.77",
        "port":23000
    },
    "txAudio":{
        "encoder":25                                    // We'll use Opus at 16kbps
    }
}
```

# Let's Go
#### 1. Create a new Qt Widgets application, give it a name, and accept other defaults - making sure you select a desktop build.
<p>
<img src="https://github.com/rallytac/pub/wiki/res/qt/qt002.png" width="400">
<img src="https://github.com/rallytac/pub/wiki/res/qt/qt003.png" width="400">
<img src="https://github.com/rallytac/pub/wiki/res/qt/qt004.png" width="400">
<img src="https://github.com/rallytac/pub/wiki/res/qt/qt005.png" width="400">
<img src="https://github.com/rallytac/pub/wiki/res/qt/qt006.png" width="400">
<img src="https://github.com/rallytac/pub/wiki/res/qt/qt007.png" width="400">
<img src="https://github.com/rallytac/pub/wiki/res/qt/qt008.png" width="400">
<p>

#### 2. Once you're through all this, open the UI designer for the main window and drag a PushButton control onto the layout.  Give it a text attribute of "***PTT***".
![image](res/qt/qt009.png)
