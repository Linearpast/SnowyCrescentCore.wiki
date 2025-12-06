### Wiki

#### 1.Capability Tool

​	**You can register a capability with very little code. And It will auto sync to client.**

​	A example to register entity capability :

```java
    /**
     * Example of Registered Entity Capability<br>
     * @see CapabilityUtils#registerEntityCapability
     * @see CapabilityUtils#registerPlayerCapability
     * @see CapabilityUtils#registerEntityCapabilityWithNetwork
     * @see CapabilityUtils#registerPlayerCapabilityWithNetwork
     */
    public static void register(){
        //If you want to invite network packets in your own mod, to use : createChannel(INSTANCE)
        //And don't forget to rewrite all the sendToClient methods in the capability class
        CapabilityChannel channel = CapabilityUtils.createChannel();
        //Register the entity capability and its network packet
        //If you want invite about player, please use CapabilityUtils.registerPlayerCapabilityWithNetwork()
        CapabilityUtils.registerEntityCapabilityWithNetwork(
                //A resourceLocation, named arbitrarily without repetition
                SheepDataCapability.key,
                //Data that needs to be registered for capability
                new EntityCapabilityRegistry.CapabilityRecord<>(
                        //Registry will create a new instance of this class
                        //And you can override the parameterless construct in this class to initialize it
                        SheepDataCapability.class,
                        //Fixed writing style, generally you don't need to modify it
                        CapabilityManager.get(new CapabilityToken<>() {}),
                        //The interface of the first parameter class can be an abstract class or not require an interface
                        //You can use it yourself: SheepDataCapability.class
                        ISheepData.class,
                        //What entities should the registered capability be attached to
                        Set.of(Sheep.class)
                ),
                channel,
                //Index+1 after use to prevent subsequent network channel conflicts
                ModChannel.getAndAddCid(),
                //Class of network packet
                SheepDataCapability.SheepCapabilityPacket.class,
                //Decoder method for network packet
                SheepDataCapability.SheepCapabilityPacket::new,
                //Encoder method for network packet
                SheepDataCapability.SheepCapabilityPacket::encode,
                //Handler method for network packet
                SheepDataCapability.SheepCapabilityPacket::handle
        );
    }
```

​	And the capabiltiy class :

```java
/**
 * The entity class of cap <br>
 * Inheriting SimpleElementCapability Sync means automatically hosting synchronization of an ID <br>
 * The IsheepData implemented only contains the property 'value' as a getter and setter <br>
 * @see SimpleEntityCapabilitySync
 */
public class SheepDataCapability extends SimpleEntityCapabilitySync<Sheep> implements ISheepData {
    public static final ResourceLocation key = new ResourceLocation(SnowyCrescentCore.MODID, "sheep_data");

    public static final String Value = "Value";

    private Integer value;

    @Override
    public Integer getValue() {
        return value;
    }

    @Override
    public void setValue(Integer value) {
        this.value = value;
        setDirty(true);
    }

    /**
     * @param tag data tag
     * @return tag
     * @see SimpleEntityCapabilitySync#toTag(CompoundTag)
     */
    @Override
    public CompoundTag toTag(CompoundTag tag) {
        if(value != null) tag.putInt(Value, value);
        return tag;
    }

    /**
     * @see SimpleEntityCapabilitySync#fromTag(CompoundTag)
     * @param tag data tag
     */
    @Override
    public void fromTag(CompoundTag tag) {
        this.value = null;
        if(tag.contains(Value)) this.value = tag.getInt(Value);
    }

    /**
     * @see SimpleEntityCapabilitySync#copyFrom(ICapabilitySync)
     * @param oldData Copy from this data to the current instance
     */
    @Override
    public void copyFrom(ICapabilitySync<?> oldData) {
        SheepDataCapability data = (SheepDataCapability) oldData;
        this.value = data.getValue();
    }

    /**
     * Network packet, you can rewrite any method inside. For the function of methods, please refer to<br>
     * {@link com.linearpast.sccore.capability.network.ICapabilityPacket} <br>
     * It is not necessary to include it in the internal class. I feel that the content is too limited and writing it inside makes it more compact and beautiful
     * @see SimpleCapabilityPacket
     */
    public static class SheepCapabilityPacket extends SimpleCapabilityPacket<Sheep> {
        /**
         * You must override the constructor of FriendlyByteBuf
         * @param buf FriendlyByteBuf
         */
        public SheepCapabilityPacket(FriendlyByteBuf buf) {
            super(buf);
        }

        /**
         * More, you must override a constructor to help you create an instance
         * @param data Cap data
         */
        public SheepCapabilityPacket(SheepDataCapability data) {
            super(data);
        }
    }

    /**
     * Return the capability key
     * @return The capability key
     */
    @Override
    public ResourceLocation getKey() {
        return new ResourceLocation(SnowyCrescentCore.MODID, "sheep_data");
    }

    /**
     * Get the default network packet, which will be called when sendToClient sends it
     * @return network packet
     * @see ICapabilitySync#getDefaultPacket()
     */
    @Override
    public SimpleCapabilityPacket<Sheep> getDefaultPacket() {
        return new SheepCapabilityPacket(this);
    }

    /**
     * This method will be called during cap initialization, such as player login <br>
     * In this example, when the sheep joins the level, this method will be called to initialize the capability
     * @param entity Target
     * @see ICapabilitySync#attachInit(Entity)
     */
    @Override
    public void attachInit(Sheep entity) {

    }

    /**
     * It is not necessary. <br>
     * Call this when capability is needed in other places <br>
     * The purpose is to simplify the method of capability get
     * @param sheep Target
     * @return Optional capability
     */
    public static Optional<SheepDataCapability> getCapability(Sheep sheep){
        return Optional.ofNullable(CapabilityUtils.getEntityCapability(
                sheep, SheepDataCapability.key, SheepDataCapability.class
        ));
    }
}
```

​	And it's interface:

```java
/**
 * The interface inheritance ICapabilitySync is required, but the interface is not necessary (you can directly use the cap class itself during registration) <br>
 * Server methods for sharing caps that may be used.
 */
public interface ISheepData extends ICapabilitySync<Sheep> {
    Integer getValue();
    void setValue(Integer value);
}
```

​	More information please implementation mod in your bulid.gradle.

#### 2.Player Animator Api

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
    "lyingType": "RIGHT",
    "heightModifier": 0.3,
    "camY": -1.3,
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
  | camY                      | Will change eye height, it is addition                       |
  | camPitch, camRoll, camYaw | The  first-person camera transformation                      |
  | withRide                  | When animation play with ride, it will run                   |

  | withRide Key        | Description                                                  |
  | ------------------- | ------------------------------------------------------------ |
  | offset              | When play animation with ride, the initial position will be relatively offset |
  | xRot, yRot          | When play animation with ride, the player's body rotation will be fixed here |
  | existTick           | When play animation with ride, the ride state will end after existTick, and auto finish the animation |
  | componentsAnimation | The all components animation with this animation             |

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

  It is almost same to animation, but the key less than.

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

More information please implementation mod in your bulid.gradle. It has java doc.