# Introduction

Armory differs itself from other libraries due to the fact that it does not make use of inventory listeners to trigger the events.

## Packets

By listening to the **Entity Properties** packet, the library is also capable of intercepting Spigot-API induced modifications. In other words, the library will detect not only modifications caused by the players themselves, but also by plugins or external causes such as the effect of pieces of equipment wearing out.