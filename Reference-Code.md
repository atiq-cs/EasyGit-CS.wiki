Primary ref: `LibGit2Sharp.Tests/BranchFixture.cs`

**Refs UpdateTarget**  
Update HEAD Tip and Detach it,

```csharp
Console.WriteLine($"Local branch {Repo.Refs.Head.CanonicalName}, remote branch {newBranch.CanonicalName}");
Repo.Refs.UpdateTarget(, newBranch.CanonicalName);
```


**UpstreamBranch**  
Update Upstream Branch,

```csharp
Console.WriteLine($"Before update {newBranch.UpstreamBranchCanonicalName}");
const string remoteName = "origin";
Repo.Branches.Update(newBranch, b => b.Remote = remoteName,
      b => b.UpstreamBranch = trackedBranchName);
Console.WriteLine($"After update {newBranch.UpstreamBranchCanonicalName}");
```