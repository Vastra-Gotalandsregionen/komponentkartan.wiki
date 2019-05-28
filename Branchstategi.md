# Behov som arbetsflödet ska uppfylla
- US ska kunna implementeras och testas utan beroenden till andra US
- Release ska vara möjlig efter varje US
- Breaking changes ska kunna hållas utanför release tills nästa planerade major-release
- PO ska kunna godkänna US (att acceptanskriterier är uppfyllda) innan test
- Testare ska kunna testa innan release av US
- Möjligt att rätta tidigare releaser
  - behovsstyrt av projekten från fall till fall
- Ska stödja pull requests från personer utanför ersättningssystemen

### Git branch-strategi
- All utveckling sker på feature-branches.
- Möjliggör oberoende utveckling av US och att det alltid är möjligt att releasa från master.
- Demo och test görs på feature-branchen. Den utvecklare som implementerar en US på feature-branch är ansvarig att synkronisera feature-branchen med master innan demo och test. 
- Den utvecklare som implementerar en US är ansvarig att merga feature-branchen till master efter demo och test (eller till branch för innehåll till kommande major-release, se nedan).

![3](https://user-images.githubusercontent.com/33897418/58466285-a69df700-8139-11e9-8ec3-f801861a07de.png)<br>
Figur 1. Feature-branches används för all utveckling

### Breaking changes läggs på separat branch tills nästa major-release
Möjliggör att alltid göra minor-releaser från master och begränsar antalet branches att uppdatera fram till nästa planerade major-release.
Innan planering av US ska det vara utrett om den innebär breaking changes (ej bakåtkompatibla ändringar). Breaking changes integreras och hålls på separat branch för innehåll i kommande major-release. Feature-branches används på vanligt sätt.
Demo och test sker på feature-branchen.
Den utvecklare som implementerar US med breaking changes på feature-branch är ansvarig att synka branchen med innehåll i nästa major-release mot master samt synka feature-branchen mot branchen med innehåll i nästa major-release. 
Den utvecklare som implementerar en US är ansvarig att mergea feature-branchen till branchen för innehåll till kommande major-release efter demo och test.
När nästa major-release ska göras mergas branchen som innehåller breaking changes till master. Release sker från master.
 
![2](https://user-images.githubusercontent.com/33897418/58466287-a69df700-8139-11e9-860a-3aa295abb802.png)<br>
Figur 2. Branchning för breaking changes som kommer i nästa major-release. branch 'maj_rel' i bilden.

### Hantering av patch-releaser
Patch-release är rättning på tidigare release som inte kan vänta till nästa release (”hot fix”).
Den utvecklare som implementerar patchen är ansvarig för att vid behov göra motsvarande rättning där behovet finns. Tex. master och branch för innehåll till kommande major-release.
 
![1](https://user-images.githubusercontent.com/33897418/58466288-a69df700-8139-11e9-83a0-54c1f0f6e645.png)<br>

### Namnkonventioner
Vi tar fram förslag, ev följa gitflow för namngivning av ex brancher, next, fixes, featurebranches mm TBD

