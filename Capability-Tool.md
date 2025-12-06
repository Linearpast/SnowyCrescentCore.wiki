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