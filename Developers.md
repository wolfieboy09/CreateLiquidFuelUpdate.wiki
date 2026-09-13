# Gradle Setup
Oh, it's so fun

> [!NOTE]
> Gradle Kotlin is used. Groovy has different syntax.

```kts
repositories {
    // Assuming you already have Create's stuff set up
    maven("https://dl.cloudsmith.io/public/wolfieboy09/liquid-fuel-reburned/maven/")

    // Needed because CLF Reburned is making Gradle complain
    maven("https://maven.latvian.dev/releases") {
        content {
            includeGroup("dev.latvian.mods")
            includeGroup("dev.latvian.apps")
        }
    }

    // KubeJS uses this
    maven("https://jitpack.io") {
        content {
            includeGroup("com.github.rtyley")
        }
    }
}

dependencies {
    implementation("dev.wolfieboy09.createliquidfuel:createliquidfuel:${property("minecraft_version")}-${property("clf_reburned_version")}") { isTransitive = false }
}
```

Now inside `gradle.properties`

```properties
clf_reburned_version=1.0.0
```

# Data Generation
```java
public class ReburnedProvider extends LiquidFuelProvider {
    public ReburnedProvider(PackOutput output) {
        super(output, MyMod.MOD_ID);
    }

    @Override
    protected void generate() {
        add(MyFluids.POOR_MAGIC)
                // How long 1 mB lasts in ticks
                .burnTime(30);

        add(MyFluids.MEDIUM_DIRT)
                .burnTime(20)
                .superHeats() // This fluid makes the blaze burner super heat
                .consumedPerTick(12); // On every tick burned, 12 mB of this fluid is consumed
    }
}
```