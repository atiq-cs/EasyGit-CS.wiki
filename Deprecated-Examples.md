## Loading User Credentials

Previously we used to do it this way,

```csharp
/// <summary>
/// Read and Parse Config file
/// </summary>
/// <param name="fullNameFromRepo">Full Name in Repo Config</param>
/// <param name="emailFromRepo">Email Address in Repo Config</param>
/// <param name="repoPath">Repository Dir/Path</param>
public async Task Load(string fullNameFromRepo, string emailFromRepo, string repoPath) {
  using System.IO.FileStream openStream = System.IO.File.OpenRead(JsonConfigFilePath);

  var root = await System.Text.Json.JsonSerializer.DeserializeAsync<Dictionary
    <string, UserCredential>>(openStream);

  if (! root.ContainsKey("default"))
    throw new InvalidOperationException($"Invalid json config file '{JsonConfigFilePath}': field " +
      "'default' missing!");

  if (! root.ContainsKey("specified"))
    throw new InvalidOperationException($"Invalid json config file '{JsonConfigFilePath}': field " +
      "'specified' missing!");

  UserCred = root["default"];
  var spCred = root["specified"];
  var dirList = spCred.Dirs;

  if (dirList == null)
    throw new InvalidOperationException($"Invalid json config file '{JsonConfigFilePath}': "
      + "field 'Dirs' missing!");

  if (dirList.Contains(repoPath)) {
    Console.WriteLine("Setting specified config for this repository.");

    UserCred = spCred;
  }

  if (fullNameFromRepo != UserCred.FullName || emailFromRepo != UserCred.Email)
    throw new InvalidOperationException("Inavlid user name or email in git config!");
}
```

## Lazy Loading JsonConfig
Before making Json Reading mandatory (putting it on constructor), we utilized this method `InstantiateJsonConfig()`,  

```csharp
private void InstantiateJsonConfig() {
  if (Config == null) {
    Config = new JsonConfig(Repo.Config.Get<string>("user.name").Value, Repo.Config.
      Get<string>("user.email").Value, GetRepoPath());
  }
}
```