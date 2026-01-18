
- Register animation with json, **This only supports the server side**

  **You can run command to generate an example animation data on your world: **

  ```
  /scc anim json generate anim example
  ```

  You can find "example.anim.json" in client :

  ```
  /saves/Your world name/datapacks/animation/sccore/example.anim.json
  ```

  Or in server : 

  ```
  /world/datapacks/animation/sccore/example.anim.json
  ```

  It is an example (example.anim.json) :

  ```json
  {
    "key": "sccore:example",
    "name": "example",
    "priority": 0,
    "lyingType": "RIGHT",
    "heightModifier": 0.3,
    "camPosOffset": {
      "x": 0.0,
      "y": -1.3,
      "z": 0.0,
      "relative": false
    },
    "camPitch": -90.0,
    "camRoll": 90.0,
    "camYaw": 90.0,
    "withRide": {
      "offset": {
        "x": 0.0,
        "y": 1.0,
        "z": 0.0
      },
      "xRot": 180.0,
      "yRot": 0.0,
      "existTick": 200,
      "componentsAnimation": [
        "sccore:example"
      ]
    }
  }
  ```

  | Key                       | Description                                                  |
  | ------------------------- | :----------------------------------------------------------- |
  | key                       | Resource location, it can not be duplication                 |
  | name                      | Animation name, only allow "^[a-zA-Z0-9_-]+$"                |
  | lyingType                 | Preset some properties of the perspective, only "RIGHT", "LEFT", "FRONT", "BACK", discard the key to disable it |
  | heightModifier            | Will change bb height, it is multiply                        |
  | camPosOffset              | Change the camera position offset on first person when animation playing |
  | camPitch, camRoll, camYaw | The  first-person camera transformation                      |
  | withRide                  | When animation play with ride, it will run                   |

  | withRide Key        | Description                                                  |
  | ------------------- | ------------------------------------------------------------ |
  | offset              | When play animation with ride, the initial position will be relatively offset |
  | xRot, yRot          | When play animation with ride, the player's body rotation will be fixed here |
  | existTick           | When play animation with ride, the ride state will end after existTick, and auto finish the animation |
  | componentsAnimation | The all components animation with this animation             |

  | camPosOffset Key | Description                                                  |
  | ---------------- | ------------------------------------------------------------ |
  | y                | When playing animation, the eye height will change according to it. (with addition) |
  | x                | When playing animation, the x offset of the camera position. (See relative) |
  | z                | When playing animation, the z offset of the camera position. (See relative) |
  | relative         | When true, the x will change with relative to camera (left reduce, right increase), the z too (back reduce, front increase). Or when false, the x and z will change with the world coordinates. |

  You can put your animation json to datapacks:

  ```
  Client: /saves/Your world name/datapacks/animation/YourModid/YourJsonName.json
  Server: /world/datapacks/animation/YourModid/YourJsonName.json
  ```

  And mod also can unzip your zip file, like :

  ```
  /datapacks/animation.zip
  /datapacks/animation/YourFileName.anim.zip
  /datapacks/animation/YourFileName.layer.zip
  ```

  

- Register raw animation with json, **This only supports the client side**

  It is an example :

  ```json
  {
    "key": "sccore:example",
    "priority": 0,
    "lyingType": "RIGHT",
    "camPosOffset": {
      "x": 0.0,
      "y": -1.3,
      "z": 0.0,
      "relative": false
    },
    "camPitch": -90.0,
    "camRoll": 90.0,
    "camYaw": 90.0,
    "withRide": {
      "offset": {
        "x": 0.0,
        "y": 1.0,
        "z": 0.0
      },
      "xRot": 180.0,
      "yRot": 0.0,
      "existTick": 200,
      "componentsAnimation": [
        "sccore:example"
      ]
    }
  }
  ```
  
  It is almost same to animation, but the key less than. (Without name and heightModifier)

  You can put your raw animation json to your resourcepacks:

  ```
  Client: /resourcepacks/animation/YourModid/YourJsonName.json
  ```

  And mod also can unzip your zip file, like :

  ```
  /resourcepacks/animation.zip
  /resourcepacks/animation/YourFileName.anim.zip
  ```



- Register layer with json,  **This only supports the server side**

  It is an example (animation.layer.json):

  ```json
  [
    {
      "key": "sccore:normal_layers",
      "priority": 42
    },
    {
  	"key": "sccore:ride_layers",
  	"priority": 43
    }
  ]
  ```

  key: Resource location, it can not be duplication

  priority: The larger the number, the higher the priority.

  

- Register animation with event, this is developer-oriented

  This is raw animation. The raw animation only work on client.

  ```java
  @Mod.EventBusSubscriber(modid = YourMod.MODID, bus = Mod.EventBusSubscriber.Bus.FORGE)
  public class RegisterRawAnimation {
      public static final ResourceLocation WaltzGentleman = new ResourceLocation(YourMod.MODID, "waltz_gentleman");
      public static final ResourceLocation WaltzLady = new ResourceLocation(YourMod.MODID, "waltz_lady");
      
      @SubscribeEvent
      public static void onRawAnimationRegister(AnimationRegisterEvent.RawAnimation event) {
          RawAnimationData waltzGentleman = RawAnimationData.create(WaltzGentleman).withRide(Ride.create().addComponentAnimation(WaltzLady));
          RawAnimationData waltzLady = RawAnimationData.create(WaltzLady).withRide(Ride.create().addComponentAnimation(WaltzGentleman));
          event.registerAnimation(WaltzGentleman, waltzGentleman);
          event.registerAnimation(WaltzLady, waltzLady);
      }
  }
  ```

  This is animation. The animation only work on server.

  ```java
  @Mod.EventBusSubscriber(modid = YourMod.MODID, bus = Mod.EventBusSubscriber.Bus.FORGE)
  public class RegisterAnimation {
      public static final ResourceLocation WaltzGentleman = new ResourceLocation(YourMod.MODID, "waltz_gentleman");
      public static final ResourceLocation WaltzLady = new ResourceLocation(YourMod.MODID, "waltz_lady");
      
      @SubscribeEvent
      public static void onRawAnimationRegister(AnimationRegisterEvent.Animation event) {
          GenericAnimationData waltzGentleman = GenericAnimationData.create(WaltzGentleman)
                  .withName("Waltz-Gentleman")
                  .withRide(Ride.create().addComponentAnimation(WaltzLady));
          GenericAnimationData waltzLady = GenericAnimationData.create(WaltzLady)
                  .withName("Waltz-Lady")
                  .withCamYaw(180)
                  .withRide(Ride.create().addComponentAnimation(WaltzGentleman));
          event.registerAnimation(WaltzGentleman, waltzGentleman);
          event.registerAnimation(WaltzLady, waltzLady);
      }
  }
  ```



- Register layer with event, this is developer-oriented

  ```java
  @Mod.EventBusSubscriber(modid = YourMod.MODID, bus = Mod.EventBusSubscriber.Bus.FORGE)
  public class RegisterLayer {
  	public static final ResourceLocation normalLayers = new ResourceLocation(YourMod.MODID, "normal_layers");
  
  	@SubscribeEvent
  	public static void onLayerRegister(AnimationRegisterEvent.Layer event) {
          event.registerLayer(normalLayers, 42);
      }
  }
  ```

- Use Animation Api

  ```java
  //Use yourself server
  MinecraftServer server;
  //Use yourself player
  Player player;
  //Use yourself animation location
  ResourceLocation location;
  
  AnimationJsonHelper jsonHelper = AnimationApi.getJsonHelper(server);
  AnimationHelper helper = AnimationApi.getHelper(player);
  AnimationDataHelper dataHelper = AnimationApi.getDataHelper();
  AnimationServiceGetterHelper serviceHelper = AnimationApi.getServiceGetterHelper(location);
  //It use to get all services
  AnimationServiceGetterHelper serviceHelper1 = AnimationApi.getServiceGetterHelper();
  ```

  And you can get it function in source code.


### More information please implementation mod in your bulid.gradle. It has java doc.