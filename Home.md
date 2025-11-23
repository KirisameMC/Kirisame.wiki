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
    compileOnly("com.github.KirisameMC:Kirisame:-SNAPSHOT")
}
```

2. Create a main class like this
```
public class ExamplePlugin implements KirisamePlugin {

    @Override
    public void onLoad(KirisameMC kirisameMC) {
    
    }

    @Override
    public void onUnload(KirisameMC kirisameMC) {
    
    }

}
```

3. Create a plugin info file "plugin.json" in your resources folder.
```
{
  "name": "example",
  "author": "hikari",
  "version": "1.0.0",
  "description": "Example Plugin",
  "minecraftVersion": "25w45a_unobfuscated",
  "main": "<Your Plugin what implement KirisamePlugin 's name there>(like this cn.catver.kirisame.plugins.example.ExamplePlugin)"
}
```