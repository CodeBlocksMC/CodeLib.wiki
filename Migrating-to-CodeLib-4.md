CodeLib 4 brings some new features for your server. These include:
- CodeLib directly installed on your server
- Better instance management
- management for player's nicknames and their skins
- A full SQL-API

## ⚙️ How to migrate
You have to do various changes on your code and references.
### 1. Dependency
Now, CodeLib uses the dependency version 4.x:
```XML
<dependency>
  <groupId>de.codeblocksmc.codelib</groupId>
  <artifactId>CodeLib</artifactId>
  <version>4.0.0</version>
</dependency>
```
> [!IMPORTANT]
> In version 3, you didn't use any `scope` with Maven. As CodeLib 4 is directly installed on your server, 
> you **have to add **``<scope>provided</scope>` to the dependency:
> ```XML
>  <dependency>
>    <groupId>de.codeblocksmc.codelib</groupId>
>   <artifactId>CodeLib</artifactId>
>   <version>4.0.0</version>
>   <scope>provided</scope> <!-- 👈 Here: IMPORTANT -->
> </dependency>
> ```

### 2. Class references
For a better structure, all utility classes have been moved into packages.
This works as the following:

| Class (< v3.4.x) | new package (v3.4.x) | new package (v4.x) |
| ---------- | -------------------- | ------------------ |
| GuiBuilder | `wrapping/GuiBuilder` | `api/wrapping/GuiBuilder` or `api/wrapping/adventure/GuiBuilder`
| ItemBuilder | `wrapping/ItemBuilder` | `api/wrapping/ItemBuilder` or `api/wrapping/adventure/ItemBuilder`
| ItemWrapper | `wrapping/ItemWrapper` | `api/wrapping/ItemWrapper` or `api/wrapping/adventure/ItemWrapper`
| EnchantmentWrapper | `wrapping/EnchantmentWrapper` | `api/wrapping/EnchantmentWrapper` or `api/wrapping/adventure/EnchantmentWrapper`
| PotionEffectWrapper | `wrapping/PotionEffectWrapper` | `api/wrapping/PotionEffectWrapper` or `api/wrapping/adventure/PotionEffectWrapper`
| SQL Templates | `/database` | `api/database/templates` |
| Location Utilities | `/locations` | `api/locations` |
| Misc utilities | `/util` | `api/util` |