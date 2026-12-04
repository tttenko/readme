```java
Get-ChildItem "$env:USERPROFILE\IdeaProjects\prm-integr\src\test\resources" -Recurse -Filter "revised_registers_v2.zip" | Select-Object Name, @{Name="SizeMB"; Expression={[math]::Round($_.Length / 1MB, 2)}}

while ($true) {
    Get-PSDrive C,D | Select-Object Name, @{
        Name="FreeGB"
        Expression={[math]::Round($_.Free / 1GB, 2)}
    }
    Start-Sleep -Seconds 2
}

```
