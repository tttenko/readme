```java

every { initiativeLookup.findInitiativeId(any()) } answers {
    if (firstArg<String>() == initiativeCrossgoal) INITIATIVE_ID else null
}

every { initiativeLookup.findInitiativeId(null) } returns null

```
