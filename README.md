```java
"{0:N2} GB" -f ((Get-ChildItem "$env:USERPROFILE\.m2\repository" -Recurse -File -Force | Measure-Object Length -Sum).Sum / 1GB)

```
