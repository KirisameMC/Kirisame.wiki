<div align="center">

# Kirisame

_Low-intrusion plugin framework_

</div>

---

## For Developer

1. Add dependency
```
repositories {
    mavenCentral()
    maven { url = uri("https://jitpack.io") }
}

dependencies {
    implementation("com.github.KirisameMC:Kirisame:-SNAPSHOT")
}
```

2. Create a main class like this
```
@KirisamePluginInfo(name = "ExamplePlugin", version = "1.0.0", author = "Hikari", minecraftVersion = "25w45a_unobfuscated")
public class ExamplePlugin implements KirisamePlugin {

    @Override
    public void onLoad(KirisameMC kirisameMC) {
    
    }

    @Override
    public void onUnload(KirisameMC kirisameMC) {
    
    }

}
```