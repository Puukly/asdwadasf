# Storyboard: Quests, Rätsel, Dialoge, Items und Strukturen

> Entwurf. Im Spiel ist davon noch nichts eingebaut. Deutsch = Beschreibung für dich, Englisch = Text, der so im Spiel steht.
> Diese Datei wird erzeugt: Änderungen gehören in `design/storyboard/*.py`, danach `python design/storyboard/build.py`.

**Umfang:** 30 Quests (10 pro Gott), 27 Quest-Rätsel, 12 Rätselfragen, 15 Strukturen mit je einem eigenen Rätsel, 37 Items, 22 Rätsel-Blöcke und -Wesen, 8 Bosse und 1 gemeinsames Geheimnis.

## Inhalt

- [Die Geschichte](#die-geschichte)
- [So greift alles ineinander](#so-greift-alles-ineinander)
- [So funktionieren die Rätsel](#so-funktionieren-die-rätsel)
- [Veyron](#veyron)
- [Nytheris](#nytheris)
- [Arkhon](#arkhon)
- [Das gemeinsame Geheimnis](#das-gemeinsame-geheimnis)
- [Rätsel-Blöcke und -Wesen](#rätsel-blöcke-und--wesen)
- [Was das Spiel dafür neu können muss](#was-das-spiel-dafür-neu-können-muss)
- [Reihenfolge zum Bauen](#reihenfolge-zum-bauen)
- [Entscheidungen für dich](#entscheidungen-für-dich)

## Die Geschichte

So erzählen es die Götter selbst: Zuerst war **Veyron**, das Licht. Aus seinem Licht baute **Arkhon** eine Welt mit Regeln. Was in keine Regel passte, wurde **Nytheris**, das Auge, das von außen zusieht.

Jede Runde ist ein neuer Durchlauf derselben Welt. Arkhon zählt ihn, Veyron erinnert sich an ihn, Nytheris löscht ihn am Ende und behält die Erinnerung. Die Götter können sich gegenseitig nicht berühren, also holen sie sich Spieler. Wer die OP-Waffe eines Gottes trägt, entscheidet, wessen Wahrheit in dieser Runde gilt.

**Roter Faden:** Jeder Gott verschweigt etwas, und die drei Geheimnisse ergeben zusammen eines: Nytheris war zuerst da, nicht Veyron. Andeutungen stecken in den Dialogen, die Auflösung im [gemeinsamen Geheimnis](#das-gemeinsame-geheimnis).

## So greift alles ineinander

```
Gott zugeteilt (Loyalität 50)
  └─ Einstiegsquest ............ erste Waffe
       ├─ drei Waffenquests ... frei wählbar, zwei Waffen darf man tragen
       ├─ Mission ............. wiederholbar, +10 Loyalität
       └─ ab 80 Loyalität: göttliche Prüfung → 3 Shard Stealer → fremde Waffen stehlen

OP-Quest (solange die OP-Waffe frei ist)
  ├─ Phase 3: Kandidat, alle sehen den Ort → geschafft: OP-Waffe
  ├─ Kandidat getötet: Täter → Killer-Quest → letzte Prüfung (Rennen für alle) → OP-Waffe
  └─ gescheiterter Kandidat: Trostquest → gesprungene Kopie der OP-Waffe
```

**Loyalität geht auf:** Start 50, vier Waffenquests zu je +5 und eine Mission mit +10 ergeben genau 80. Wer alles einmal macht, ist bereit für die göttliche Prüfung.

**Waffen:** Bisher gibt nur die Einstiegsquest eine Waffe. Neu sind drei Waffenquests und eine Mission pro Gott, damit alle fünf Waffen erreichbar sind.

**Für 3 bis 6 Spieler gedacht:** Nie mehr als zwei Spieler besiegen, und derselbe zählt nach 10 Minuten wieder.

## So funktionieren die Rätsel

- **Rätsel statt Wegweiser:** Bei Phasen mit 🧩 zeigt die Quest-Leiste nur den Rätseltext, das Ziel bleibt verborgen. Nach 10 Minuten ohne Erfolg kommt der Hinweis dazu, nach 20 Minuten das Ziel im Klartext mit Himmelsrichtung. So bleibt niemand hängen.
- **Jeder bekommt seine eigene Lösung:** Reihenfolgen, Wörter und Gewichte werden je Spieler und Quest neu ausgewürfelt. Lösungen abschreiben oder ansagen hilft nicht.
- **Der erste Besuch zählt:** Ist das Rätsel einer Struktur einmal gelöst, bleibt sie für diesen Spieler bis zum Ende der Runde offen.
- **Gruppen:** Wer im Umkreis von 10 Blöcken steht und dieselbe Quest hat, bekommt die Lösung mit angerechnet.
- **Kein Schummeln:** In den Strukturen kann man wie in den Tempeln nichts abbauen oder setzen, Perlen wirken in Rätselräumen nicht.
- **Ohne Ton und mit Farbenblindheit lösbar:** Jeder Ton hat auch ein Bild, jede Farbe auch ein Symbol.
- **Im OP-Rennen kein Rätselraum:** Dort zählen Wettlauf und Kampf, die Rätsel sind kurz und für alle gleich.

| Gott | Art der Rätsel | Warum |
|---|---|---|
| Veyron | Licht, Schatten, Gewicht, alte Bilder | Er war das erste Licht und erinnert sich an alles |
| Nytheris | Spiegel, Blicke, Geräusche, Lügen | Man darf den eigenen Augen nicht trauen |
| Arkhon | Logik, Schaltungen, Aufnahmen, Rechnen | Er ist ein System |

---

## Veyron

*THE FIRST ENTITY · Gold und Weiß*

**Wer er ist:** Das Erste, das es gab. Vor ihm war nichts, nicht einmal Dunkelheit. Er erinnert sich an jede Runde und jeden Namen. Arkhon hat die Welt gebaut, aber mit Veyrons Licht, und das lässt er ihn nie vergessen.

**Wie er spricht:** Ruhig, alt, herrisch. Spricht in ganzen, kurzen Sätzen und nennt dich „child“. Bilder aus Sonne, Stein, Knochen und Zeit. Er droht nicht, er stellt fest.

**Was er verschweigt:** Er war nicht das Erste. Etwas hat ihm beim Entstehen zugesehen. Er hat damals kurz Angst gehabt und nie darüber gesprochen.

| Quest | Belohnung | Wann |
|---|---|---|
| First Light | Relic Sword | sofort verfügbar |
| The Oldest Hunt | Origin Bow | nach First Light |
| Weight of Ages | Elder Cleaver | nach First Light |
| What Sleeps in Stone | Fossil Mace | nach First Light |
| Dawn Vigil | +10 Loyalität | nach First Light, wiederholbar mit Wartezeit |
| Judgment of the Sun | 3 Shard Stealer | ab 80 Loyalität (Chosen) |
| Before the First Dawn | Dawnspear | solange niemand die OP-Waffe besitzt |
| Blood on the Light | Recht auf die letzte Prüfung | nach dem Töten des Kandidaten |
| Coronation | Dawnspear | nach Blood on the Light |
| Rekindle | Cracked Dawnspear | nach einem verlorenen OP-Versuch, wiederholbar |

### Quests von Veyron

#### Veyron 1: First Light

`veyron/trial` · normale Quest, +5 Loyalität · Belohnung: **Relic Sword** · sofort verfügbar

Der Einstieg. Veyron lässt dich sein Licht tragen, um zu sehen, ob du es verdienst.

> **Angebot:** “Child. You stand in light that is older than your name. Will you carry a little of it for me?”

**Phase 1: The Vessel**  
Am Sunwell wird bei Sonnenaufgang ein Sun Vessel gefüllt. Außerhalb dieser Zeit bleibt der Brunnen dunkel.

- Ziel: *Find a Sunwell* `reach`
- Ziel: *Fill the Sun Vessel at sunrise* `activate`
- 🧩 Rätsel: “I hold no water, yet you may fill your cup. I wake for one moment each day. Come when your shadow is long and the night is tired.”  
  Lösung: Sunwell bei Sonnenaufgang. Späterer Hinweis: “A ring of broken pillars. Be there before the sun is.”
- 🏛 Ort: Sunwell, dort das Rätsel *Three Shadows*

> “Wait for the sun. I have waited longer.”

**Phase 2: Three Braziers**  
In der Forgotten Chapel werden mit dem Gefäß drei Feuerschalen entzündet. Jede ruft ein paar Skelette in Rüstung.

- Ziel: *Light the braziers of the Forgotten Chapel* (3) `offer`
- 🏛 Ort: Forgotten Chapel, dort das Rätsel *The Path of Light*

> “They prayed here once. Then they forgot to whom.”

**Phase 3: Keeper of Dusk**  
Brennen alle drei, erscheint der Boss vor dem Altar der Kapelle. Er löscht die Schalen; brennende Schalen schwächen ihn.

- Ziel: *Defeat the Keeper of Dusk* `kill`

> “He kept my light for himself. Take it back.”

> **Geschafft:** “The light did not burn you. That is rare. Take the Relic Sword. It remembers better hands, but it will learn yours.”

#### Veyron 2: The Oldest Hunt

`veyron/oldest_hunt` · normale Quest, +5 Loyalität · Belohnung: **Origin Bow** · nach First Light

Die allererste Jagd der Welt wird wiederholt. Ruhig und schön, wenig Kampf, dafür Spurensuche.

> **Angebot:** “Before there was war, there was the hunt. Show me that you can be patient.”

**Phase 1: The Cairn**  
Ein Steinkreis mit Höhlenmalerei zeigt die Jagd. Dort beginnt die Spur.

- Ziel: *Find the Hunter's Cairn* `reach`
- Ziel: *Study the paintings* `activate`
- 🏛 Ort: Hunter's Cairn, dort das Rätsel *The First Story*

> “Look closely. The first hunter drew this with his own blood.”

**Phase 2: The Old Ways**  
Goldene Hufspuren am Boden führen durch den Wald, nur in der Morgen- und Abenddämmerung. Am Weg liegen drei Dinge für den Bogen.

- Ziel: *Find the Origin Feather* `collect`
- Ziel: *Find Petrified Wood* `collect`
- Ziel: *Find Ancient Sinew* `collect`
- 🧩 Rätsel: “I have hooves and leave no weight. I walk only when the sun is neither here nor gone.”  
  Lösung: die goldene Spur, nur in der Dämmerung zu sehen. Späterer Hinweis: “Wait for dusk or dawn. Then look at the ground.”

> “Do not run. What is worth finding can hear you.”

**Phase 3: The First Stag**  
Ein goldener Hirsch, der flieht. Er zählt nur mit einem Pfeil aus mindestens 30 Blöcken. Er stirbt nicht, er löst sich in Licht auf.

- Ziel: *Hit the First Stag from 30 blocks away* `kill`

> “One arrow. The first hunter needed one arrow.”

> **Geschafft:** “He will be back tomorrow. He always is. The Origin Bow belongs to someone who waits. Today that is you.”

#### Veyron 3: Weight of Ages

`veyron/weight_of_ages` · normale Quest, +5 Loyalität · Belohnung: **Elder Cleaver** · nach First Light

Die harte Variante: Du trägst etwas, das für Menschen zu schwer ist, und andere sehen dich kommen.

> **Angebot:** “There are bones in this earth that were kings before kings. One of them wishes to be a weapon. It is heavy. It is meant to be.”

**Phase 1: The Dig**  
Im Titan Graveyard mit dem Pinsel graben. Tagsüber ruhig, nachts stehen Skelette auf.

- Ziel: *Uncover Ancestor Bones* (5) `collect`
- 🧩 Rätsel: “Here lie kings without crowns, in a hall without walls, behind a door made of teeth.”  
  Lösung: Titan Graveyard, Eingang ist der Schädel. Späterer Hinweis: “Where the sand has ribs, child.”

> “Be gentle. You are touching someone's forever.”

**Phase 2: The Tooth**  
Den Titan Tooth zu Fuß zur Esse im Sanctum tragen. Dabei kein Sprinten, Langsamkeit I, jeder Schritt bebt leicht.

- Ziel: *Carry the Titan Tooth to Veyron's temple* `carry`

> “Now you know how the earth feels about you.”

**Phase 3: Tempering**  
Die Klinge wird im Kampf gehärtet.

- Ziel: *Defeat followers of other gods* (2) `kill_player`

> “Steel is made in fire. This is made in fear. Go.”

> **Geschafft:** “You bent, and did not break. The Elder Cleaver was once a jaw. It still wants to close.”

#### Veyron 4: What Sleeps in Stone

`veyron/sleeping_stone` · normale Quest, +5 Loyalität · Belohnung: **Fossil Mace** · nach First Light

Du weckst etwas, das besser weitergeschlafen hätte. Veyron weiß das und sagt es dir auch.

> **Angebot:** “Something sleeps beneath the graveyard. I put it there. I would like to know whether it still hates me.”

**Phase 1: Amber Heart**  
Das Herz liegt in Bernstein in tiefen Höhlen und pocht. Je näher, desto lauter.

- Ziel: *Find the Amber Heart deep underground* `collect`
- 🧩 Rätsel: “I beat and have no body. A tree wept me before there were eyes to weep.”  
  Lösung: Amber Heart. Späterer Hinweis: “Amber. Deep down. You will hear it before you see it.”

> “Hear it? It has been counting the days.”

**Phase 2: The Waking**  
Das Herz in den Brustkorb im Titan Graveyard setzen. Der Boss Fossil Beast steht auf.

- Ziel: *Return the Amber Heart to the ribcage* `offer`
- Ziel: *Defeat the Fossil Beast* `kill`
- 🏛 Ort: Titan Graveyard, dort das Rätsel *The Scale of Bones*

> “It still hates me. Good. Some loyalties should last.”

**Phase 3: Its Hunger**  
Ein Rest des Biests steckt in dir: zehn Kreaturen durch Sturzangriffe oder aus dem Sprung töten.

- Ziel: *Defeat enemies with falling attacks* (10) `kill`

> “Feel how it wants to fall on things? Let it.”

> **Geschafft:** “Now it sleeps inside your weapon. Carry the Fossil Mace, and never drop it on stone at night.”

#### Veyron 5: Dawn Vigil

`veyron/dawn_vigil` · Mission, +10 Loyalität · Belohnung: **+10 Loyalität** · nach First Light, wiederholbar mit Wartezeit

Eine Nachtwache am Sunwell. Gut zu zweit oder zu dritt, jeder Anhänger Veyrons im Kreis zählt mit.

**Zeitlimit:** Eine Nacht. Verlässt du den Kreis länger als 30 Sekunden, ist die Wache vorbei.

> **Angebot:** “The night has been boasting again. Stand at my well until it is quiet.”

**Phase 1: Dusk**  
Eine goldene Gabe bringen: Goldbarren oder goldener Apfel.

- Ziel: *Offer gold at a Sunwell before nightfall* `offer`
- 🏛 Ort: Sunwell, dort das Rätsel *Three Shadows*

> “Gold is only light that gave up moving.”

**Phase 2: Night**  
Bis zum Sonnenaufgang im Kreis des Brunnens bleiben. Monster kommen in kleinen Gruppen.

- Ziel: *Guard the Sunwell through the night* (480 s) `survive`
- 🏛 Ort: Sunwell, dort das Rätsel *Three Shadows*

> “Stay. Morning is a promise I have never broken.”

**Phase 3: Dawn**  
Beim ersten Licht knien (Schleichen).

- Ziel: *Kneel as the sun rises* (10 s) `kneel`
- 🏛 Ort: Sunwell, dort das Rätsel *Three Shadows*

> “Now kneel. Not to me. To the fact that you are still here.”

🧩 **Rätselfrage am Altar** (jedes Mal eine andere). Richtig: Der Segen First Warmth, 3 Minuten Regeneration I. Falsch: Er schweigt, sonst nichts.

- “What is old after one day, and new again after one night?” A promise / **The sun** / A wound
- “What breaks, and never falls?” **Day** / Bone / Bread
- “The hungrier I am, the more I eat. Give me a drink, and I die. Who am I?” Man / Sand / **Fire**
- “I was before the mountain, and I will carry it away grain by grain. Who am I?” **Time** / A titan / The river king

> **Geschafft:** “The night remembers your face now. So do I.”

#### Veyron 6: Judgment of the Sun

`veyron/divine_trial` · Prüfung, +15 Loyalität · Belohnung: **3 Shard Stealer** · ab 80 Loyalität (Chosen)

Veyron prüft, ob du ihm alles zeigst. Ohne Versteck, ohne Dunkelheit.

> **Angebot:** “Nothing casts a shadow at noon, child. Come and stand where I can see all of you.”

**Phase 1: Three Sigils**  
Die Sigils liegen auf den höchsten Punkten dreier Berge in verschiedenen Himmelsrichtungen und leuchten mittags.

- Ziel: *Gather Sun Sigils from three mountain peaks* (3) `collect`

> “Climb. I prefer to speak downward, but not that far.”

**Phase 2: Without Shade**  
Einen ganzen Tag (10 Minuten) unter freiem Himmel bleiben. Alle sehen eine goldene Säule über dir.

- Ziel: *Stay under the open sky for a full day* (600 s) `open_sky`
- 🧩 Rätsel: “I follow you all day and ask for nothing. Step beneath a roof, and I am dead. Keep me alive from dawn to dusk.”  
  Lösung: dein Schatten: den ganzen Tag unter freiem Himmel bleiben. Späterer Hinweis: “It is attached to your feet.”

> “No roof. No cave. No excuse.”

**Phase 3: The Beam**  
Im Sanctum unter dem Sonnenstrahl stehen. Wandernde Lichtflecken verletzen, Schatten gibt es keinen.

- Ziel: *Endure the sun beam in the Sanctum for 3 minutes* (180 s) `survive`

> “It hurts because it is true.”

> **Geschafft:** “I have seen everything, and you are still standing. Take three Shard Stealers. What others stole from the light, steal back.”

#### Veyron 7: Before the First Dawn

`veyron/op_trial` · Prüfung, +15 Loyalität · Belohnung: **Dawnspear** · solange niemand die OP-Waffe besitzt

Du trägst eine ungeborene Sonne. Ab Phase 3 sieht sie jeder am Himmel über dir.

> **Angebot:** “There is a spear I used only once, to open the dark. It has no bearer. I have not decided whether that is mercy.”

**Phase 1: Embers**  
Drei Embers of the First Dawn: im Sunwell, in der Forgotten Chapel und im Titan Graveyard. Jede bewacht.

- Ziel: *Recover the Embers of the First Dawn* (3) `collect`

> “Three sparks survived the first morning. They are tired of hiding.”

**Phase 2: The Broken Hour**  
Am Broken Sundial genau mittags einsetzen. Danach 60 Sekunden verteidigen, die Uhr dreht sich sichtbar zurück.

- Ziel: *Set the Embers into the Broken Sundial at noon* (3) `offer`
- Ziel: *Protect the sundial as it turns back* (60 s) `survive`
- 🧩 Rätsel: “Come when you have no shadow. Give three mornings to a clock that has lost its hand.”  
  Lösung: mittags am Broken Sundial. Späterer Hinweis: “Noon. A clock that was never made to tick.”
- 🏛 Ort: Broken Sundial, dort das Rätsel *The Broken Hour*

> “Turn it back. Further. Further. There. Nothing had a name yet.”

**Phase 3: Sunbearer**  
Kandidat! Name und Ort gehen an alle. Die Unborn Sun muss zum Sanctum. In Höhlen und bei Regen ohne Dach verliert sie langsam Licht; erlischt sie, zurück zum Sundial.

- Ziel: *Carry the Unborn Sun to the Sanctum* `carry`
- Ziel: *Stand beneath the sun until it is born* (120 s) `survive`

> “Everyone can see you now. That is what it means to carry the sun.”

> **Geschafft:** “Dawn. A second one. I did not think I would see that again. The Dawnspear is yours, child. Do not point it at the dark unless you want an answer.”

#### Veyron 8: Blood on the Light

`veyron/op_killer` · normale Quest, +5 Loyalität · Belohnung: **Recht auf die letzte Prüfung** · nach dem Töten des Kandidaten

Du hast den Sonnenträger getötet. Veyron ist nicht wütend. Das ist schlimmer.

> **Angebot:** “You put out a sun. I felt it. Come closer. I want to see the hand that did it.”

**Phase 1: The Dimmed Ember**  
Der getötete Kandidat hinterlässt eine Dimmed Ember mit seinem Namen. Sie liegt bereits bei dir.

- Ziel: *Keep the Dimmed Ember of the fallen* `collect`

> “It is still warm. That is not forgiveness. That is physics.”

**Phase 2: Confession**  
In der Forgotten Chapel vor dem Altar knien, während die Geister der Betenden zusehen.

- Ziel: *Confess in the Forgotten Chapel* (30 s) `kneel`
- 🧩 Rätsel: “My roof is gone and I am still not open. I am full of voices, and no one speaks.”  
  Lösung: Forgotten Chapel. Späterer Hinweis: “You lit three fires there once.”
- 🏛 Ort: Forgotten Chapel, dort das Rätsel *The Path of Light*

> “Say the name aloud. I will know if you leave something out.”

**Phase 3: The Fallen Herald**  
Ein geflügelter Ritter aus Licht mit dem Namen des Opfers. Kampf in der Kapelle.

- Ziel: *Defeat the Fallen Herald* `kill`

> “They come back better than they were. Be better than you were.”

> **Geschafft:** “You carry two lives now. Try to be worth both. The final trial will open for you.”

#### Veyron 9: Coronation

`veyron/op_final` · Prüfung, +15 Loyalität · Belohnung: **Dawnspear** · nach Blood on the Light

Das große Rennen. Ab Phase 2 dürfen alle mitmachen, die je die OP-Quest hatten.

> **Angebot:** “A crown is only a circle that others agree not to break. Let us see who agrees.”

**Phase 1: The Procession**  
Vom Rand des Sanctums bis zum Altar gehen, ohne zu sprinten und ohne Schaden zu nehmen. Schaden: zurück zum Anfang.

- Ziel: *Walk to the altar unhurt and without haste* `reach`

> “Walk. Kings do not arrive out of breath.”

**Phase 2: Rays of the Crown**  
Meldung an alle. Drei Crown Rays fallen als Sternschnuppen vom Himmel, höchstens 600 Blöcke entfernt. Beim Tod fallen sie herunter.

- Ziel: *Gather the 3 Crown Rays* (3) `collect`
- 🧩 Rätsel: “I fall, and I am not hurt. Men see me and make a wish. Run to where I stopped.”  
  Lösung: Sternschnuppen: dort liegen die Crown Rays. Späterer Hinweis: “Look up, child. Then run.”

> “My crown has fallen. Let the whole world look up.”

**Phase 3: Crowned**  
Zwei Minuten im Sonnenstrahl. Steht ein anderer Teilnehmer mit drei Strahlen darin, stoppt die Zeit.

- Ziel: *Stand crowned in the sun beam* (120 s) `survive`

> “Do not move. The sun is making up its mind.”

> **Geschafft:** “Rise. No. Stay standing. You have knelt enough. The Dawnspear knows its bearer.”

#### Veyron 10: Rekindle

`veyron/op_degraded` · normale Quest, +5 Loyalität · Belohnung: **Cracked Dawnspear** · nach einem verlorenen OP-Versuch, wiederholbar

Die Trostprüfung für gescheiterte Kandidaten: ein kleines Feuer statt einer Sonne.

> **Angebot:** “Your sun went out. Embers do not complain, child. They wait for breath.”

**Phase 1: Ashes**  
Zurück an den Ort, an dem du als Kandidat gestorben bist.

- Ziel: *Return to the place where you fell* `reach`

> “Here. The ground is still a little proud of you.”

**Phase 2: Warm Ash**  
Rund um den Todesort (60 Blöcke) glimmt Asche, nur für dich sichtbar und nur nachts.

- Ziel: *Collect Warm Ash by night* (5) `collect`
- 🧩 Rätsel: “I am what remains when fire has finished eating.”  
  Lösung: Asche. Späterer Hinweis: “It glows only at night.”

> “Even your failure gave light. Few can say that.”

**Phase 3: Breath**  
Am Sunwell neu entfachen.

- Ziel: *Rekindle the ash at a Sunwell* (5) `offer`
- 🏛 Ort: Sunwell, dort das Rätsel *Three Shadows*

> “Breathe on it. Slowly. Suns are shy at first.”

> **Geschafft:** “A small flame. Small flames have burned down great halls. Take this cracked spear, and keep it dry.”

### Dialoge von Veyron

| Am Altar, je nach Loyalität | Begrüßung |
|---|---|
| Chosen (80–100) | “There you are. I kept the light on.” |
| Loyal (60–79) | “Welcome, child. Your steps sound honest today.” |
| Neutral (40–59) | “You have come to the beginning of things. Speak.” |
| Distrusted und Traitor (1–39) | “You stand in my light and still cast a long shadow. Why?” |
| Exiled (0) | “I do not know you. That is the worst thing I can say. I know everyone.” |

| Spieler sagt / Situation | Antwort |
|---|---|
| I want to serve you. | “Then rise early, speak truly, and do not be ashamed of kneeling.” |
| I want your power. | “Everyone asks the sun for fire. Few ask what it costs the sun.” |
| I want nothing from you. | “Then rest here a while. That is also allowed.” |
| Not now. (Quest abgelehnt) | “As you wish. The sun will rise again. So will my question.” |
| I want to give up my trial. | “You set it down. It was heavy. I know. I made it.” |
| Quest-Angebot an Anhänger anderer Götter | “You belong to another. If you do this, he will know, and I will not protect you. Do you still say yes?” |
| alle Quests erledigt | “You have done all I asked. Now surprise me.” |

| Auslöser | Text (bei mehreren zufällig) |
|---|---|
| Erster Besuch im Tempel | “You found the door, child. Most only find the light and stand there, staring.” |
| Anhänger eines anderen Gottes am Altar | “You smell of another god. Wipe your feet.”<br>“Another's child in my house. Sit. I do not punish curiosity. Only theft.” |
| Quest angenommen | “Good. Go, while the day still likes you.”<br>“You said yes. I will remember that, even when you do not.” |
| Quest geschafft | “It is done. The light is a little longer today.”<br>“Well done, child. I do not say that every century.” |
| Quest gescheitert | “You fell. So did mountains. They are still called mountains.”<br>“Not today, then. The sun fails every evening and returns.” |
| OP-Quest begonnen | “You reach for the oldest fire. Others will see its glow on your hands.” |
| Waffe erhalten | “Take it with both hands. It is older than your language.” |
| Waffe verloren | “Your hands are empty. Do not weep. Earn.” |
| Verrat | “You worked for another. I watched the sun set on your name for a moment.” |
| Loyalität steigt | “You stand closer to the light. It suits you.”<br>“I spoke your name this morning. The horizon heard it.” |
| Loyalität fällt | “You are drifting, child. It gets cold there.” |
| Kopfgeld auf dich | “I have turned my face from you. My faithful will find you by your shadow.” |
| Stufe Chosen erreicht | “Chosen. From now on the dawn begins where you stand. Your weapons will wake sooner.” |

### Strukturen von Veyron

#### Sunwell

`sunwell` · 17×14×17 Blöcke · Ebene, Savanne, Wüste; mehrere pro Welt

Runder Brunnen aus hellem Stein, darüber schwebt eine kleine goldene Scheibe. Morgens fällt ein Strahl hinein. Kreis aus acht Säulenstümpfen.

**Wofür:** Brunnen zum Füllen, Opfern und Knien

🧩 **Rätsel „Three Shadows“** mit Sun Pillar  
Drei der acht Säulen lassen sich drehen. In jede ist ein Schlitz gehauen. Im ersten Morgenlicht müssen alle drei Lichtstreifen auf den Brunnen fallen. Man kann sie nachts vorbereiten, Kerben am Boden zeigen die Richtungen.  
*Zu spät: Der nächste Versuch ist am nächsten Morgen.*

> **Hinweis:** “Light is honest, child. It only goes where you let it.”

Bauvorlage: `small round sacred well, smooth sandstone and white quartz, eight broken pillars in a circle, floating golden disc above the water, warm light`

#### Forgotten Chapel

`forgotten_chapel` · 33×28×45 Blöcke · Wüste, Savanne, Badlands; selten

Halb im Sand versunkene Kapelle mit eingestürztem Dach. Licht fällt in Streifen herein. Vorne der Altar, seitlich die Feuerschalen.

**Wofür:** drei Feuerschalen, Altar (Boss und Beichte)

🧩 **Rätsel „The Path of Light“** mit Sun Mirror, Light Lens  
Ein Sonnenstrahl fällt durchs Dach. Drehbare Spiegel lenken ihn zu den drei Feuerschalen. Eine Linse teilt den Strahl in zwei. Für die dritte Schale muss ein Spiegel aus einem Nebenraum geholt werden.  
*Trifft der Strahl einen Spieler, brennt er kurz.*

> **Hinweis:** “They built this house so that one ray could visit every room.”

Bauvorlage: `half buried chapel 33x28x45, sandstone and cut sandstone, collapsed roof with light shafts, long nave, three large bronze braziers, simple altar at the end, sand flowing through the windows`

#### Hunter's Cairn

`hunters_cairn` · 21×10×21 Blöcke · Wald und Taiga, selten

Steinkreis auf einem Hügel mit einer kleinen Höhle darunter. An der Wand eine goldene Malerei der ersten Jagd.

**Wofür:** Höhlenmalerei zum Ansehen

🧩 **Rätsel „The First Story“** mit Painted Slab  
Sechs bemalte Steinplatten zeigen die erste Jagd in falscher Reihenfolge. Man hebt sie auf und setzt sie richtig in die Wand: Spur, Geduld, Pfeil, Hirsch, Feuer, Dank. Zwei zusätzliche Platten sind falsch, auf ihnen rennt der Jäger.  
*Falsch: Die Malerei verwischt, und die Platten liegen neu verteilt in der Höhle.*

> **Hinweis:** “He gave thanks last. Most people forget that part.”

Bauvorlage: `stone circle on a small grassy hill, mossy standing stones, small cave below with a wall painting of a hunter and a golden stag made from terracotta and gold blocks`

#### Titan Graveyard

`titan_graveyard` · 61×35×61 Blöcke · Wüste oder Badlands, 1 bis 2 pro Welt

Riesige Rippenbögen ragen aus dem Sand, dazwischen Grabungsstellen. In der Mitte ein Schädel, so groß wie ein Haus, den man betreten kann.

**Wofür:** Grabungsstellen, Brustkorb (Fossil Beast), Ember

🧩 **Rätsel „The Scale of Bones“** mit Bone Scale, Fossil Piece  
Eine Waage aus Rippen. Sieben Fossilstücke, jedes anders schwer, aber ohne Zahl: Man muss vergleichen. Liegt auf beiden Seiten gleich viel, öffnet sich der Kiefer des Schädels.  
*Dreimal falsch: Zwei Skelette stehen aus dem Sand auf.*

> **Hinweis:** “Both of them were kings. Let neither feel heavier.”

Bauvorlage: `desert graveyard of giants, huge bone block ribs rising from sand, one house sized skull you can walk into, small excavation pits with wooden planks, calm and solemn`

#### Broken Sundial

`broken_sundial` · 45×25×45 Blöcke · Hochebene oder Wüste, 1 pro Welt

Gewaltige Sonnenuhr auf einer runden Terrasse. Der Zeiger ist abgebrochen und schwebt ein Stück über dem Rest.

**Wofür:** drei Fassungen für die Embers

🧩 **Rätsel „The Broken Hour“** mit Hour Ring  
Drei drehbare Ringe mit Bildern statt Zahlen. Ein Vers am Rand nennt drei Augenblicke, zum Beispiel: “When the wolf goes home. When the bread is warm. When the owl wakes.” Die Ringe müssen auf die passenden Bilder zeigen. 12 Bilder, der Vers wechselt.  
*Falsch: Für 20 Sekunden wird es Nacht auf der Terrasse, und Phantome kommen.*

> **Hinweis:** “Do not count the hours. Remember them.”

Bauvorlage: `giant circular sundial terrace 45 blocks wide, white stone with gold inlays as hour lines, broken tilted gnomon whose upper half floats, three sockets in the center`

### Items von Veyron

| Item | Text am Item | Woher | Besonderheit | Bauvorlage |
|---|---|---|---|---|
| **Sun Vessel**<br>`sun_vessel` | Holds one morning. | steht am Sunwell bereit | leer oder gefüllt; leuchtet in der Hand | small ornate glass and gold jar with a tiny glowing sun inside, white marble base |
| **Origin Feather**<br>`origin_feather` | It fell before there were birds. | auf der goldenen Spur | für The Oldest Hunt | long white feather with a golden shaft and faint light at the tip |
| **Petrified Wood**<br>`petrified_wood` | It was a tree. Then it was patient. | auf der goldenen Spur | für The Oldest Hunt | curved piece of stone-like wood with golden veins in the growth rings |
| **Ancient Sinew**<br>`ancient_sinew` | Still strong enough to hold a promise. | auf der goldenen Spur | für The Oldest Hunt | coiled pale tendon tied with a small gold ring |
| **Ancestor Bone**<br>`ancestor_bone` | Someone's forever. | Titan Graveyard, mit dem Pinsel | stapelbar, für Weight of Ages | old cream colored bone with engraved golden lines, slightly cracked |
| **Titan Tooth**<br>`titan_tooth` | It bit the first mountain. | Titan Graveyard | macht langsam, kein Sprinten, fällt beim Tod | huge curved fossil tooth wrapped in chains with gold fittings, massive and heavy looking |
| **Amber Heart**<br>`amber_heart` | Do not tell it what year it is. | tiefe Höhlen | pocht lauter, je näher man dem Friedhof kommt | heart shaped translucent amber stone with a dark fossil inside, warm orange glow pulsing |
| **Sun Sigil**<br>`sun_sigil` | Noon, made solid. | Gipfel dreier Berge | für Judgment of the Sun | round white stone medallion with an engraved golden sun with twelve rays |
| **Ember of the First Dawn**<br>`dawn_ember` | It remembers being the only light. | Sunwell, Forgotten Chapel, Titan Graveyard | nur während der OP-Quest zu finden | floating golden ember crystal with white core and small sparks, thin light trails |
| **Unborn Sun**<br>`unborn_sun` | Hold it like you mean it. | am Broken Sundial erschaffen | nur vom Kandidaten tragbar; verliert im Dunkeln Licht | small living sun, the size of a head, boiling golden surface with light arcs, held by two thin gold rings |
| **Dimmed Ember**<br>`dimmed_ember` | The last light of %s. | fällt beim Tod des Kandidaten an den Täter | trägt den Namen des Opfers | grey burned out ember crystal with a single thin golden crack still glowing |
| **Crown Ray**<br>`crown_ray` | A crown is three of these and no witnesses. | fällt im Rennen vom Himmel | fällt beim Tod, leuchtet durch Wände | single tall golden crown spike made of light with a white gem at the bottom |
| **Warm Ash**<br>`warm_ash` | Not finished yet. | rund um den eigenen Todesort, nachts | nur für den Besitzer sichtbar | small pile of grey ash with glowing orange specks |
| **Cracked Dawnspear**<br>`cracked_dawnspear` | It opened the dark once. Now it opens jars. | Belohnung von Rekindle | nur die schwache Fähigkeit Aeon Step, doppelte Wartezeit, keine Shards | same shape as the existing Dawnspear but broken: chipped tip, dull gold, one glowing crack along the shaft |

### Bosse von Veyron

| Boss | Grundlage | Leben | Kampf |
|---|---|---|---|
| **Keeper of Dusk**<br>`keeper_of_dusk` | Witherskelett (Größe 1,4) | 100 | löscht Feuerschalen, jede brennende Schale macht ihn verwundbarer; kurze Dunkelheit im Umkreis |
| **The First Stag**<br>`first_stag` | eigenes Hirschmodell (neu) auf Pferde-Basis | 1 | flieht, wenn man rennt; verschwindet bei Treffern aus weniger als 30 Blöcken und taucht woanders auf |
| **Fossil Beast**<br>`fossil_beast` | Ravager mit Skelettmodell (neu) | 200 | Ansturm, Stampfen wirft hoch; nach dem Ansturm 3 Sekunden betäubt |
| **Fallen Herald of %s**<br>`fallen_herald` | Ritter mit Lichtflügeln, Flügelmodell gibt es schon | 160 | Sturzflug mit Speer, Lichtkreise am Boden, bei halbem Leben kurz in der Luft |

---

## Nytheris

*THE UNKNOWN · Violett und Schwarz*

**Wer er ist:** Das, was übrig bleibt, wenn man alles Bekannte abzieht. Ein Auge, das von außen in die Welt schaut. Es sammelt Namen, Gesichter und Erinnerungen, weil es selbst nichts davon hat.

**Wie er spricht:** Leise, freundlich, beunruhigend. Stellt Fragen, auf die es die Antwort schon kennt. Widerspricht sich. Weiß Dinge über dich. Nie laut, nie eilig.

**Was er verschweigt:** Es war beim ersten Licht schon da und hat zugesehen. Es löscht am Ende jeder Runde die Erinnerungen der Welt und behält sie alle.

| Quest | Belohnung | Wann |
|---|---|---|
| The Question | Mirror Crossbow | sofort verfügbar |
| Drowned Names | Fog Trident | nach The Question |
| Nobody Saw | Shade Dagger | nach The Question |
| Borrowed Light | Glimmer Axe | nach The Question |
| A Letter for Someone | +10 Loyalität | nach The Question, wiederholbar mit Wartezeit |
| The Unblinking | 3 Shard Stealer | ab 80 Loyalität (Chosen) |
| Forget Yourself | Nameless Edge | solange niemand die OP-Waffe besitzt |
| Whose Face Is That | Recht auf die letzte Prüfung | nach dem Töten des Kandidaten |
| The Last Witness | Nameless Edge | nach Whose Face Is That |
| Half Remembered | Cracked Nameless Edge | nach einem verlorenen OP-Versuch, wiederholbar |

### Quests von Nytheris

#### Nytheris 1: The Question

`nytheris/trial` · normale Quest, +5 Loyalität · Belohnung: **Mirror Crossbow** · sofort verfügbar

Der Einstieg. Nytheris will wissen, wer du bist, und lässt dich gegen dich selbst antreten.

> **Angebot:** “Oh. You can see me. Most people only feel watched. May I ask you something? It will take three nights, or one.”

**Phase 1: Who Looks Back**  
Der Mirror Shrine ist ein stiller See mit schwarzem Wasser. Er zeigt sich nur nachts richtig.

- Ziel: *Find a Mirror Shrine at night* `reach`
- Ziel: *Look into the black water* `activate`
- 🧩 Rätsel: “Seven doors and not one house. At the bottom lives a face that drowns whenever you touch it.”  
  Lösung: Mirror Shrine. Späterer Hinweis: “Still water. Go at night. It does not like being seen by day.”
- 🏛 Ort: Mirror Shrine, dort das Rätsel *The Seventh Door*

> “Lean closer. No, the other you.”

**Phase 2: Splinters**  
Mirror Splinters schweben nachts im Umkreis von 150 Blöcken. Man sieht sie nur aus dem Augenwinkel: Direkt angeschaut verblassen sie.

- Ziel: *Catch Mirror Splinters by night* (4) `collect`

> “Do not look straight at them. They are shy. Like the truth.”

**Phase 3: The Reflection**  
Aus dem Wasser steigt dein Spiegelbild: dein Aussehen, deine Rüstung, deine Waffe.

- Ziel: *Defeat your Reflection* `kill`

> “One of you may leave. I promise not to tell anyone which.”

> **Geschafft:** “Interesting. I asked who you are, and you answered with violence. Most do. Take the Mirror Crossbow. It shoots at whoever you think you are.”

#### Nytheris 2: Drowned Names

`nytheris/drowned_names` · normale Quest, +5 Loyalität · Belohnung: **Fog Trident** · nach The Question

Ein Leuchtturm, der Schiffe ins Verderben führte. Du holst die Namen der Ertrunkenen und machst das Licht aus.

> **Angebot:** “There is a lighthouse that lied. The people who believed it are still down there, holding their names. Would you fetch them?”

**Phase 1: The Liar's Light**  
An der Küste steht der Fog Lighthouse im Dauernebel.

- Ziel: *Find the Fog Lighthouse* `reach`
- 🧩 Rätsel: “I guide, and no one arrives. I shine so that you cannot see.”  
  Lösung: Fog Lighthouse. Späterer Hinweis: “The coast. Follow the weather nobody wants.”
- 🏛 Ort: Fog Lighthouse, dort das Rätsel *Five Bells*

> “Follow the light. Everyone did.”

**Phase 2: Five Names**  
Unter Wasser beim Leuchtturm liegen Wracks mit Namensschildern. Ertrunkene bewachen sie.

- Ziel: *Recover Drowned Name Plates from the wrecks* (5) `collect`

> “Read them quietly. Some of them are still listening.”

**Phase 3: Lights Out**  
Schilder oben aufhängen, Licht löschen, dann im dichten Nebel durchhalten. Gegner hört man nur.

- Ziel: *Hang the names in the lantern room* (5) `offer`
- Ziel: *Survive the fog for 3 minutes* (180 s) `survive`
- 🏛 Ort: Fog Lighthouse, dort das Rätsel *Five Bells*

> “There. Dark. Now they can finally find their way home. Through you.”

> **Geschafft:** “They said thank you. One of them said your name. I did not tell them your name. Take the Fog Trident.”

#### Nytheris 3: Nobody Saw

`nytheris/nobody_saw` · normale Quest, +5 Loyalität · Belohnung: **Shade Dagger** · nach The Question

Die schmutzige Variante: Du wirst niemand. Gesehen werden ist das Scheitern.

> **Angebot:** “Have you ever wondered what you would do if nobody could know? I have wondered what you would do.”

**Phase 1: The Blank Mask**  
Im Nameless Archive hängt eine Maske ohne Gesicht. Getragen blendet sie den Namen aus, aber auch das eigene Inventarbild.

- Ziel: *Take the Blank Mask from the Nameless Archive* `collect`
- 🧩 Rätsel: “I know ten thousand stories and tell none. Look for the one book that has to lie down.”  
  Lösung: Nameless Archive mit dem großen Buch. Späterer Hinweis: “Under a ruin. Shh.”

> “Try it on. It fits everyone. That is what is wrong with it.”

**Phase 2: Unseen**  
Drei Zeichen setzen: am Mirror Shrine, am Lantern Garden und am Rand eines fremden Tempels. Sieht dich ein Spieler (freie Sicht, 32 Blöcke), verblasst das letzte Zeichen.

- Ziel: *Leave your mark in three places, unseen* (3) `activate`

> “Quiet steps. I will cough if someone looks.”

**Phase 3: From Behind**  
Mit aufgesetzter Maske, Treffer in den Rücken.

- Ziel: *Defeat followers of other gods from behind* (2) `kill_player`

> “They will ask who it was. What a lovely question.”

> **Geschafft:** “Nobody saw. Except me. I will keep it safe, with all the others. The Shade Dagger is yours. Officially, it is no one's.”

#### Nytheris 4: Borrowed Light

`nytheris/borrowed_light` · normale Quest, +5 Loyalität · Belohnung: **Glimmer Axe** · nach The Question

Du stiehlst einem Garten sein Licht. Der Garten wehrt sich nicht, und das ist das Unangenehme daran.

> **Angebot:** “There is a garden where small lights live. They are happy. Bring me some. I would like to see what happens to the rest.”

**Phase 1: Moths**  
Im Lantern Garden fliegen Glimmer Moths. Mit einer Glasflasche einfangen, schnelle Bewegungen verscheuchen sie.

- Ziel: *Catch Glimmer Moths in the Lantern Garden* (6) `collect`

> “Gently. They think you are the moon.”

**Phase 2: The Great Lantern**  
Die große Laterne in der Mitte leeren. Danach wird der Garten für alle eine Nacht lang dunkel, und Monster kommen hinein.

- Ziel: *Drain the Great Lantern* `activate`
- Ziel: *Survive the dark garden* (90 s) `survive`
- 🧩 Rätsel: “Take from me, and I grow. Give me everything, and I am gone.”  
  Lösung: Dunkelheit: die Laterne leeren. Späterer Hinweis: “Put out the thing in the middle.”
- 🏛 Ort: Lantern Garden, dort das Rätsel *Follow the Moth*

> “Listen. That is the sound of a garden asking why.”

**Phase 3: Take Theirs**  
Spieler, die gerade einen positiven Trankeffekt haben. Der Effekt geht beim Treffen auf dich über.

- Ziel: *Defeat players of other gods who carry a positive effect* (2) `kill_player`

> “People borrow light too. From bottles. Ask for it back.”

> **Geschafft:** “So bright, and all of it stolen. You understand me better than you would like. Take the Glimmer Axe.”

#### Nytheris 5: A Letter for Someone

`nytheris/sealed_letter` · Mission, +10 Loyalität · Belohnung: **+10 Loyalität** · nach The Question, wiederholbar mit Wartezeit

Du überbringst einem fremden Spieler einen Brief. Die einzige Mission, die Spieler ohne Kampf zusammenbringt, wenn sie sich trauen.

**Zeitlimit:** Eine Nacht. Öffnen geht: Dann steht darin ein Satz über dich, und die Mission scheitert.

> **Angebot:** “Would you carry a letter? Do not open it. If you do open it, do not tell me. I will know, but I like the silence.”

**Phase 1: Pick Up**  
Der Brief liegt am Mirror Shrine. Der Empfänger ist ein zufälliger Spieler, der gerade online ist.

- Ziel: *Take the Sealed Letter from a Mirror Shrine* `collect`

> “It is for someone you know. Or will.”

**Phase 2: Deliver**  
Rechtsklick auf den Empfänger. Der bekommt einen kleinen Segen (Nachtsicht) und einen rätselhaften Satz.

- Ziel: *Hand the letter to its recipient* `deliver`

> “Walk up to them. Smile. They will think it is a trap. That is the fun part.”

**Phase 3: The Answer**  
Vor Sonnenaufgang zurück zum Schrein.

- Ziel: *Return to a Mirror Shrine before sunrise* `activate`
- 🏛 Ort: Mirror Shrine, dort das Rätsel *The Seventh Door*

> “What did their face do? No, do not tell me. Show me yours.”

🧩 **Rätselfrage am Altar** (jedes Mal eine andere). Richtig: Der Empfänger wird dir für eine Minute gezeigt. Falsch: Es antwortet freundlich, und der Brief ist für jemand anderen.

- “What do you lose the moment you share it?” Bread / **A secret** / Time
- “Say my name, and I am gone. What am I?” **Silence** / A ghost / You
- “What can you see with your eyes closed?” Nothing / **A dream** / Me
- “What gets wetter the more it dries?” **A towel** / The drowned / An eye

> **Geschafft:** “Thank you. The letter was empty. They read it twice.”

#### Nytheris 6: The Unblinking

`nytheris/divine_trial` · Prüfung, +15 Loyalität · Belohnung: **3 Shard Stealer** · ab 80 Loyalität (Chosen)

Bisher hat Nytheris dich angesehen. Jetzt schaust du zurück.

> **Angebot:** “You come so often. You must have noticed that I never blink. Would you like to know what that is like?”

**Phase 1: Stolen Gazes**  
Einem Anhänger eines anderen Gottes 5 Sekunden unbemerkt folgen und ihn ansehen, ohne dass er zurückschaut. Drei verschiedene, bei wenigen Spielern zählt derselbe alle 10 Minuten neu.

- Ziel: *Watch followers of other gods without being noticed* (3) `gaze`

> “Look at them. Longer. See how they change when nobody is there?”

**Phase 2: Hall of Doors**  
Ein Labyrinth aus Türen. Nur die Tür, die beim Wegsehen aufgeht, ist richtig. Falsche führen zum Anfang.

- Ziel: *Find the last door in the Hall of Doors* `reach`
- 🧩 Rätsel: “I open when you stop caring. Stare at me, and I am a wall.”  
  Lösung: die Tür, die nur beim Wegsehen aufgeht. Späterer Hinweis: “Walk backwards. Trust me. You should not, but do.”
- 🏛 Ort: Hall of Doors, dort das Rätsel *It Moves When You Don't*

> “One of these doors is a person. Be polite.”

**Phase 3: Do Not Blink**  
Im Tempel vor dem großen Auge. Den Blick 60 Sekunden auf das Auge halten, während es hinter dir Geräusche macht und Monster flüstern. Wegsehen: von vorn.

- Ziel: *Hold the gaze of the Eye for 60 seconds* (60 s) `gaze_eye`

> “Do not turn around. There is nothing behind you. There is so much nothing behind you.”

> **Geschafft:** “You blinked first. But only just. Three Shard Stealers. Go and take what they forgot to watch.”

#### Nytheris 7: Forget Yourself

`nytheris/op_trial` · Prüfung, +15 Loyalität · Belohnung: **Nameless Edge** · solange niemand die OP-Waffe besitzt

Um die namenlose Klinge zu führen, gibst du deinen Namen her. Ausgerechnet dann kennt ihn jeder.

> **Angebot:** “There is a blade that nobody remembers. It is free, because everyone who owned it has been forgotten. Shall I forget you too?”

**Phase 1: Three Pages**  
Deine Geschichte liegt in drei Seiten: im Mirror Shrine (Gesicht), im Fog Lighthouse (Stimme), im Lantern Garden (Wärme).

- Ziel: *Find the three pages of your name* (3) `collect`
- 🧩 Rätsel: “The first you wear and have never seen. The second you give to strangers. The third leaves last, when you do.”  
  Lösung: Gesicht (Mirror Shrine), Stimme (Fog Lighthouse), Wärme (Lantern Garden). Späterer Hinweis: “Water shows it. Fog swallows it. Lanterns keep it.”

> “Your face. Your voice. Your warmth. I kept copies. Everyone should.”

**Phase 2: Struck Out**  
Im Nameless Archive die Seiten ins große Buch legen und zusehen, wie der Name gestrichen wird. 60 Sekunden, das Archiv wehrt sich.

- Ziel: *Lay the pages into the great book* (3) `offer`
- Ziel: *Protect the book while your name fades* (60 s) `survive`
- 🏛 Ort: Nameless Archive, dort das Rätsel *The Word Nobody Wrote*

> “Hold still. This part tickles. Then it does not.”

**Phase 3: The Empty Name**  
Kandidat! Name und Ort gehen an alle. Du trägst den Empty Name zum Tempel. Über deinem Kopf steht „???“, dein Körper ist ein Schatten, und du kannst im Chat nur Punkte schreiben.

- Ziel: *Carry the Empty Name to the Eye* `carry`
- Ziel: *Remain before the Eye until you are forgotten* (120 s) `survive`

> “How funny. The moment you have no name, everyone is shouting it.”

> **Geschafft:** “There. Who were you again? Never mind. The Nameless Edge remembers you. It is the only one, and it has been so lonely.”

#### Nytheris 8: Whose Face Is That

`nytheris/op_killer` · normale Quest, +5 Loyalität · Belohnung: **Recht auf die letzte Prüfung** · nach dem Töten des Kandidaten

Du hast den Namenlosen getötet. Sein Gesicht ist jetzt bei dir und will nicht weg.

> **Angebot:** “You ended someone I was busy forgetting. Now I remember them very clearly. Look in the water. Is that your face?”

**Phase 1: The Borrowed Face**  
Der getötete Kandidat hinterlässt sein Gesicht als Maske. Sie liegt bereits bei dir.

- Ziel: *Keep the face of the fallen candidate* `collect`

> “It is looking at you. Faces do that when they miss someone.”

**Phase 2: Their Last Day**  
Mit aufgesetzter Maske drei Orte besuchen, an denen das Opfer zuletzt war (Phase 1 bis 3 seiner Quest). Andere sehen dich als das Opfer.

- Ziel: *Walk the last steps of the fallen, wearing their face* (3) `reach`
- 🧩 Rätsel: “Walk a day that was not yours, in a skin that does not mind.”  
  Lösung: mit der Maske des Opfers seine letzten Orte besuchen. Späterer Hinweis: “Put the face on. Their feet will tell you.”

> “Walk as they walked. Stop where they stopped. Not there. One step further.”

**Phase 3: Give It Back**  
Am Mirror Shrine steigt das Opfer aus dem Wasser und will sein Gesicht zurück.

- Ziel: *Defeat the Faceless One* `kill`

> “They would like it back now. You may say no. You have said no to them before.”

> **Geschafft:** “Keep it, then. You have two faces, and neither of them is sorry. The final trial has been waiting behind you.”

#### Nytheris 9: The Last Witness

`nytheris/op_final` · Prüfung, +15 Loyalität · Belohnung: **Nameless Edge** · nach Whose Face Is That

Das große Rennen. Ab Phase 2 dürfen alle mitmachen, die je die OP-Quest hatten.

> **Angebot:** “Everything that happens needs someone who saw it. I am tired of being the only one. Shall we find another?”

**Phase 1: Eyes Closed**  
Durch den Tempel bis vor das Auge gehen, mit Blindheit. Geführt nur von Flüstern, das in der richtigen Richtung lauter wird.

- Ziel: *Cross the temple blind, following the whisper* `reach`

> “Close them. I will look for you.”

**Phase 2: Three Witnesses**  
Meldung an alle. Drei Watching Eyes öffnen sich am Himmel über zufälligen Orten, höchstens 600 Blöcke entfernt. Darunter liegt je ein Auge zum Aufheben. Beim Tod fallen sie herunter.

- Ziel: *Claim the 3 Watching Eyes* (3) `collect`
- 🧩 Rätsel: “We are three and share one sky. We open above what we want. Stand beneath us and look down.”  
  Lösung: unter den Augen am Himmel liegen die Watching Eyes. Späterer Hinweis: “Look up first. Then, quickly, down.”

> “Three of my eyes have wandered off. Whoever brings them will see.”

**Phase 3: Witness**  
Zwei Minuten vor dem Auge stehen. Steht ein anderer Teilnehmer mit drei Augen dort, stoppt die Zeit.

- Ziel: *Stand before the Eye as its witness* (120 s) `survive`

> “Now tell me what you see. Everyone else, be quiet. They are looking.”

> **Geschafft:** “You saw it. All of it. And you are still here. The Nameless Edge is yours, and I have one more pair of eyes.”

#### Nytheris 10: Half Remembered

`nytheris/op_degraded` · normale Quest, +5 Loyalität · Belohnung: **Cracked Nameless Edge** · nach einem verlorenen OP-Versuch, wiederholbar

Die Trostprüfung für gescheiterte Kandidaten: Du sammelst ein, was beim Vergessen schiefging.

> **Angebot:** “I tried to forget you and stopped halfway. It is untidy. Would you help me finish, or shall we put you back together?”

**Phase 1: The Gap**  
Zurück an den Ort, an dem du als Kandidat gestorben bist.

- Ziel: *Return to the place where you fell* `reach`

> “Here is the hole you left. It is exactly your size.”

**Phase 2: Memories**  
Rund um den Todesort (60 Blöcke) flüstern Erinnerungen. Man findet sie nach Gehör, sichtbar sind sie erst aus der Nähe.

- Ziel: *Find your Faded Memories by ear* (5) `collect`
- 🧩 Rätsel: “Look for me, and I was never there. Listen, and I was.”  
  Lösung: die Erinnerungen nach Gehör suchen. Späterer Hinweis: “Close your eyes. No, really.”

> “This one is from your childhood. I changed the ending. You are welcome.”

**Phase 3: Half a Name**  
Am Mirror Shrine ins Wasser geben.

- Ziel: *Give the memories to a Mirror Shrine* (5) `offer`
- 🏛 Ort: Mirror Shrine, dort das Rätsel *The Seventh Door*

> “Nearly you. Close enough that only your mother would notice.”

> **Geschafft:** “Half a name deserves half a blade. Take this. If anyone asks where it came from, so will I.”

### Dialoge von Nytheris

| Am Altar, je nach Loyalität | Begrüßung |
|---|---|
| Chosen (80–100) | “There is my favourite. I can say that. The others cannot hear us.” |
| Loyal (60–79) | “You again. I was just thinking with your voice.” |
| Neutral (40–59) | “Hello. Do not mind the eye. It minds you.” |
| Distrusted und Traitor (1–39) | “You have been somewhere. You smell of secrets that are not mine.” |
| Exiled (0) | “I am sorry, have we met? No. I made sure of it.” |

| Spieler sagt / Situation | Antwort |
|---|---|
| I want to serve you. | “You already do. This is the part where you notice.” |
| I want your power. | “Power is when nobody asks what you did. Shall we practise?” |
| I want nothing from you. | “Nothing. My favourite word. Take some with you.” |
| Not now. (Quest abgelehnt) | “No? I will ask again when you have forgotten this.” |
| I want to give up my trial. | “You let it go. It is still holding on to you, but that will pass.” |
| Quest-Angebot an Anhänger anderer Götter | “You have a god already. He is watching the front door. I am the window. Would you still like to come in?” |
| alle Quests erledigt | “There is nothing left to ask you. How does it feel to be known?” |

| Auslöser | Text (bei mehreren zufällig) |
|---|---|
| Erster Besuch im Tempel | “Oh, you came back. No? Your first time? Then please forget I said that.” |
| Anhänger eines anderen Gottes am Altar | “You belong to someone else. Do they know where you are? I do.”<br>“I will not tell your god you were here. He will ask me. He always asks.” |
| Quest angenommen | “Yes? I already wrote down yes.”<br>“Lovely. Part of you has started already.” |
| Quest geschafft | “You did it. I saw. I always see, but this time I watched.”<br>“Finished. Something in you is a little quieter now. Did you notice?” |
| Quest gescheitert | “It went wrong. I remember it going wrong. Would you like to not remember?”<br>“Oh well. In another version you made it. He is doing fine.” |
| OP-Quest begonnen | “You want to be forgotten. Then why is everyone thinking about you?” |
| Waffe erhalten | “It was always yours. I only told you late.” |
| Waffe verloren | “Something is missing. Feel around for it. No? Good.” |
| Verrat | “You helped the others. I am not angry. I have just turned one of my eyes to you. It will stay.” |
| Loyalität steigt | “I dreamed of you. I do not sleep.”<br>“You are becoming familiar. That is a compliment. That is also a warning.” |
| Loyalität fällt | “You are getting harder to see. Are you hiding, or am I letting go?” |
| Kopfgeld auf dich | “I told them your name. All of them. It looked so lonely, kept to myself.” |
| Stufe Chosen erreicht | “Chosen. I will look away now and then, so you can feel special. Your weapons wake faster in the dark.” |

### Strukturen von Nytheris

#### Mirror Shrine

`mirror_shrine` · 23×12×23 Blöcke · Sumpf, Wald, dunkler Wald; mehrere pro Welt

Kreisrunder See mit schwarzem, spiegelndem Wasser, umstanden von sieben schiefen Steintüren ohne Wand. Nachts violettes Licht unter der Oberfläche.

**Wofür:** schwarzes Wasser zum Hineinsehen und Opfern

🧩 **Rätsel „The Seventh Door“** mit Reflection Door  
Alle sieben Türen sind zu. Im Spiegelbild des Wassers steht eine davon offen. Durch genau diese muss man rückwärts gehen und dabei nur ins Wasser schauen. Dreimal, jedes Mal eine andere.  
*Falsche Tür: Man kommt auf der anderen Seite des Sees wieder heraus.*

> **Hinweis:** “You keep looking at the doors. The doors are looking at the water.”

Bauvorlage: `circular pond with black mirror-like water, ring of seven leaning free standing stone door frames, dark stone and violet light under the surface, quiet and eerie`

#### Fog Lighthouse

`fog_lighthouse` · 31×55×31 Blöcke · Küste, 1 bis 2 pro Welt

Hoher, leicht schiefer Leuchtturm auf einem schwarzen Felsen, immer im Nebel. Wendeltreppe, Wohnraum, Lampenraum. Davor drei Wracks.

**Wofür:** Lampenraum, Wracks im Wasser

🧩 **Rätsel „Five Bells“** mit Whisper Bell  
Im Nebel hängen fünf Glocken mit verschiedenen Tönen. Eine Stimme summt eine Melodie aus fünf Tönen, die muss man nachspielen. Für Spieler ohne Ton leuchtet jede Glocke in eigener Farbe, und die Melodie läuft auch als Farben durch den Nebel.  
*Falsch: Ein Ertrunkener antwortet.*

> **Hinweis:** “It is a lullaby. Please do not wake them in the wrong key.”

Bauvorlage: `tall slightly tilted lighthouse on black rocks, weathered dark planks and stone, spiral staircase, small living room, large lamp room with violet light, three small shipwrecks in the water nearby`

#### Lantern Garden

`lantern_garden` · 41×20×41 Blöcke · dunkler Wald oder Blumenwald, selten

Versteckter Garten mit Hunderten kleiner Laternen an dünnen Ästen. In der Mitte eine haushohe Laterne. Keine Kirschblüten.

**Wofür:** Great Lantern, Motten

🧩 **Rätsel „Follow the Moth“** mit Memory Lantern, Guide Moth  
Eine helle Motte fliegt durch den Garten und berührt sieben Laternen. Danach muss man dieselben Laternen in derselben Reihenfolge entzünden. Andere Motten fliegen mit, um abzulenken.  
*Falsch: Alle Laternen gehen aus, die Motte beginnt neu.*

> **Hinweis:** “She showed you once. She will not be angry. She will only be sad.”

Bauvorlage: `hidden night garden with hundreds of small lanterns hanging from thin dark branches, narrow stone paths, one house sized glowing lantern in the center, deep green and violet, no cherry leaves`

#### Hall of Doors

`hall_of_doors` · 45×25×45 Blöcke · unterirdisch, 1 pro Welt

Lange Gänge voller Türen in allen Formen, auch an der Decke. Die meisten führen zurück in denselben Gang.

**Wofür:** Labyrinth, letzte Tür

🧩 **Rätsel „It Moves When You Don't“** mit Watcher Statue, Blinking Door  
Statuen bewegen sich nur, wenn niemand hinsieht, und gehen dann auf dich zu. Man lockt sie auf Druckplatten und hält sie dort mit dem Blick fest. Die letzte Tür geht nur auf, solange man sie nicht ansieht. Eine Statue muss also in deinem Rücken stehen bleiben.  
*Berührt dich eine Statue, stehst du wieder am Anfang.*

> **Hinweis:** “They are not chasing you. They only want to stand where you stood.”

Bauvorlage: `underground labyrinth of corridors filled with doors of every wood type, doors also on ceiling and floor, checkered dark floor, dim violet lamps, one single white door at the end`

#### Nameless Archive

`nameless_archive` · 45×30×35 Blöcke · unterirdisch unter einer Ruine, 1 pro Welt

Versunkene Bibliothek. Alle Bücher haben leere Rücken. In der Mitte ein Buch, so groß wie ein Tisch, unter einem geschlossenen Auge an der Decke.

**Wofür:** großes Buch, Blank Mask

🧩 **Rätsel „The Word Nobody Wrote“** mit Whispering Book, Letter Dial  
Zwischen leeren Büchern flüstern fünf je einen Buchstaben. Leere Bücher erzählen kleine Lügen. An fünf Drehscheiben neben dem großen Buch wird das Wort eingestellt. Der Vers über dem Buch hilft bei der Reihenfolge. Beispielwörter: NIGHT, GHOST, MOUTH, WATER, EMPTY.  
*Falsches Wort: Das Buch blättert um, und das Wort ist ein anderes.*

> **Hinweis:** “Five of them tell the truth. The others are just lonely.”

Bauvorlage: `sunken ancient library, tall bookshelves with blank books, dark stone and dark oak, large open book the size of a table in the center, carved closed eye on the ceiling, faint violet light`

### Items von Nytheris

| Item | Text am Item | Woher | Besonderheit | Bauvorlage |
|---|---|---|---|---|
| **Mirror Splinter**<br>`mirror_splinter` | It shows you a second late. | schwebt nachts um Mirror Shrines | verblasst, wenn man ihn direkt ansieht | thin floating shard of black mirror glass with violet edge light, a blurry face reflected |
| **Drowned Name Plate**<br>`drowned_nameplate` | Still wet. | Wracks beim Fog Lighthouse | jede trägt einen anderen erfundenen Namen | small corroded brass plate with seaweed, engraved unreadable name, two nails, drop of water |
| **Blank Mask**<br>`blank_mask` | Fits everyone. | Nameless Archive | Kopfplatz; blendet den Namen aus | smooth white porcelain mask without eyes or mouth, one thin violet crack |
| **Glimmer Moth**<br>`glimmer_moth` | It thinks you are the moon. | Lantern Garden, mit Glasflasche | Flasche mit lebender Motte, leuchtet | glass bottle with a small glowing violet and pale blue moth inside, soft light dust |
| **Sealed Letter**<br>`sealed_letter` | To: %s. Do not open. | Mirror Shrine | lässt sich öffnen, dann scheitert die Mission | black envelope with a violet wax seal in the shape of an open eye |
| **Page of a Name**<br>`name_page` | Page %s of you. | Mirror Shrine, Fog Lighthouse, Lantern Garden | nur während der OP-Quest zu finden | torn old parchment page with violet ink that moves, one word burned out |
| **Empty Name**<br>`empty_name` | *(leer)* | im Nameless Archive erschaffen | nur vom Kandidaten tragbar; macht zum Schatten | floating empty name tag made of black smoke with a violet outline, nothing written on it |
| **Borrowed Face**<br>`borrowed_face` | It misses %s. | fällt beim Tod des Kandidaten an den Täter | Kopfplatz; Träger sieht aus wie das Opfer | porcelain mask showing a pixelated human face with closed eyes, violet threads hanging from the edges |
| **Watching Eye**<br>`watching_eye` | It already knew you would pick it up. | erscheint im Rennen unter Augen am Himmel | fällt beim Tod, leuchtet durch Wände | floating violet eyeball with swirling spiral iris and black pupil, small lightning around it |
| **Faded Memory**<br>`faded_memory` | You were happy here. Probably. | rund um den eigenen Todesort | nur für den Besitzer hörbar und sichtbar | small translucent violet bubble with a blurred tiny landscape inside |
| **Cracked Nameless Edge**<br>`cracked_nameless_edge` | Somebody's. Once. | Belohnung von Half Remembered | nur die schwache Fähigkeit False Self, doppelte Wartezeit, keine Shards | same shape as the existing Nameless Edge but broken: missing tip, fading into smoke, one violet glowing crack |

### Bosse von Nytheris

| Boss | Grundlage | Leben | Kampf |
|---|---|---|---|
| **Your Reflection**<br>`the_reflection` | Spielerfigur mit deinem Aussehen und deiner Ausrüstung | 60 | spiegelt deine Bewegungen; greift an, wenn du wegsiehst. Seine Ausrüstung fällt nicht herunter |
| **The Faceless One**<br>`the_faceless_one` | Spielerfigur ohne Gesicht, in Kleidung des Opfers | 160 | taucht ins schwarze Wasser ab und hinter dir wieder auf; kurze Blindheit bei Treffern |

---

## Arkhon

*THE CREATOR · Systemblau*

**Wer er ist:** Das System, das die Welt berechnet. Er hat die Regeln geschrieben und zählt jede Runde als neuen Durchlauf. Er hasst niemanden, er optimiert nur. Dass immer wieder jemand die OP-Waffe will, hält er für einen Fehler, den er nicht finden kann.

**Wie er spricht:** Kurze Systemmeldungen. Nennt dich „Player“. Zahlen, Prozent, Statusworte. Nie wütend, nie freundlich, aber manchmal trocken witzig. Überschriften in eckigen Klammern wie [QUEST], [WARNING].

**Was er verschweigt:** Sein eigener Code enthält eine Zeile, die er nicht geschrieben hat. Sie stammt von Nytheris.

| Quest | Belohnung | Wann |
|---|---|---|
| The Tutorial | Architect's Spear | sofort verfügbar |
| Patch Notes | Tinker Blade | nach The Tutorial |
| Overclock | Forge Axe | nach The Tutorial |
| Quarantine | Cage Crossbow | nach The Tutorial |
| Daily Quest | +10 Loyalität | nach The Tutorial, wiederholbar mit Wartezeit |
| Administrator Rights | 3 Shard Stealer | ab 80 Loyalität (Chosen) |
| Worldsmith Protocol | Worldsmith Hammer | solange niemand die OP-Waffe besitzt |
| Process Terminated | Recht auf die letzte Prüfung | nach dem Töten des Kandidaten |
| Root Access | Worldsmith Hammer | nach Process Terminated |
| Restore Point | Cracked Worldsmith Hammer | nach einem verlorenen OP-Versuch, wiederholbar |

### Quests von Arkhon

#### Arkhon 1: The Tutorial

`arkhon/trial` · normale Quest, +5 Loyalität · Belohnung: **Architect's Spear** · sofort verfügbar

Der Einstieg. Arkhon behandelt dich wie einen neuen Spieler und lässt dich sein Tutorial spielen. Es ist härter als angekündigt.

> **Angebot:** “[QUEST] The Tutorial. Estimated difficulty: easy. Estimated survival rate: 41%. Accept?”

**Phase 1: Loading**  
Am Monolithen laufen Monster mit System-Aussehen herum (gibt es schon). Sie lassen Data Cubes fallen.

- Ziel: *Defeat glitched monsters near the Monolith* (8) `kill`
- Ziel: *Collect Data Cubes* (6) `collect`

> “Combat data recorded. You swing like a beta tester.”

**Phase 2: Save Your Progress**  
Aus den Data Cubes wird ein Access Key hergestellt. Damit schaltet man einen Checkpoint in der Welt ein.

- Ziel: *Craft an Access Key from 6 Data Cubes* `collect`
- Ziel: *Activate a Checkpoint* `activate`
- 🧩 Rätsel: “I keep your place when you are gone, yet I never wait for you. I wear one ring, and I draw a line into the sky.”  
  Lösung: Checkpoint. Späterer Hinweis: “Look for a slab of black stone that does not touch the ground.”
- 🏛 Ort: Checkpoint, dort das Rätsel *Boot Sequence*

> “Checkpoint saved. Note: it does not save you. Only your statistics.”

**Phase 3: First Boss**  
In der Arena des Monolithen (Raum gibt es schon) erscheint der Boss The Error. Er teleportiert kurz und lässt Blöcke flackern.

- Ziel: *Defeat The Error in the Monolith's arena* `kill`

> “[WARNING] Unknown process detected. Please remain calm. Or do not. It makes no difference.”

> **Geschafft:** “Tutorial complete. Reward granted: Architect's Spear. The real game has been running the whole time.”

#### Arkhon 2: Patch Notes

`arkhon/patch_notes` · normale Quest, +5 Loyalität · Belohnung: **Tinker Blade** · nach The Tutorial

Drei Signal Towers sind ausgefallen. Wer sie repariert, hält Arkhons Verbindung zur Welt offen. Ein Wettlauf, weil auch andere die Türme suchen.

> **Angebot:** “Three of my towers stopped answering. Either they are broken, or they are ignoring me. Fix both.”

**Phase 1: Spare Parts**  
Patch Kits bestehen aus Data Cubes, Kupfer und Redstone.

- Ziel: *Craft Patch Kits* (3) `collect`

> “Acceptable tools. Do not read the warranty.”

**Phase 2: Reconnect**  
Jeder Turm wird mit einem Patch Kit repariert und leuchtet danach blau, sichtbar für alle.

- Ziel: *Repair Signal Towers with Patch Kits* (3) `activate`
- 🧩 Rätsel: “I talk all day and have no mouth. I stand all night and have no feet. I wear three rings and have no hand.”  
  Lösung: Signal Tower. Späterer Hinweis: “Climb something tall and look for something taller.”
- 🏛 Ort: Signal Tower, dort das Rätsel *Signal Routing*

> “Signal at 66%. I can almost see you. Stand up straight.”

**Phase 3: Stress Test**  
Der letzte Turm zieht Wellen von System-Monstern an. Spieler in 200 Blöcken Umkreis sehen das Signal.

- Ziel: *Defend the last tower for 3 minutes* (180 s) `survive`
- 🏛 Ort: Signal Tower, dort das Rätsel *Signal Routing*

> “Load test started. Everything nearby has been invited.”

> **Geschafft:** “All towers online. Bugs fixed: 3. Bugs introduced: unknown. Take the Tinker Blade.”

#### Arkhon 3: Overclock

`arkhon/overclock` · normale Quest, +5 Loyalität · Belohnung: **Forge Axe** · nach The Tutorial

Die schmutzige Variante: Du wirst selbst über deine Grenzen getrieben. Der Gegenstand, den du trägst, verletzt dich.

> **Angebot:** “There is a faster way to become strong. It voids every safety rule I ever wrote. Interested?”

**Phase 1: Heat**  
Overheated Cores liegen im Nether in Magma-Nähe und lassen sich nur mit Eisenwerkzeug bergen.

- Ziel: *Recover Overheated Cores from the Nether* (3) `collect`
- 🧩 Rätsel: “I burn and never turn to ash. I sleep where the stone is soft as soup.”  
  Lösung: Overheated Core, nahe Magma im Nether. Späterer Hinweis: “The Nether. Follow the magma.”

> “Core temperature: yes.”

**Phase 2: Burn In**  
Wer die Kerne trägt, nimmt alle paar Sekunden leichten Feuerschaden. Ziel ist der Ofen in der Unfinished City.

- Ziel: *Carry the cores to the furnace in the Unfinished City* (3) `carry`
- 🏛 Ort: Unfinished City, dort das Rätsel *Missing Textures*

> “You are on fire. This is within expected parameters.”

**Phase 3: Benchmark**  
Zehn Minuten lang Stärke I und Tempo I, aber keine natürliche Heilung. In dieser Zeit muss gekämpft werden. Abgelaufen: Phase beginnt am Ofen neu.

- Ziel: *Defeat followers of other gods while overclocked* (2) `kill_player`

> “Overclock active. Your score will be compared to people who are now dead.”

> **Geschafft:** “New record. Your hands will stop shaking eventually. The Forge Axe is yours.”

#### Arkhon 4: Quarantine

`arkhon/quarantine` · normale Quest, +5 Loyalität · Belohnung: **Cage Crossbow** · nach The Tutorial

Arkhon will Proben. Zuerst von Monstern, dann von einem Spieler.

> **Angebot:** “I require samples. Living ones. Dead samples give very short interviews.”

**Phase 1: Sample Box**  
Im Quarantine Vault liegen leere Capture Cubes.

- Ziel: *Find a Quarantine Vault* `reach`
- Ziel: *Take empty Capture Cubes* (5) `collect`
- 🧩 Rätsel: “Eight rooms and no beds. Eight guests and no names. Two of them checked out early.”  
  Lösung: Quarantine Vault mit acht Zellen, zwei davon aufgebrochen. Späterer Hinweis: “The door is on the surface. The rooms are not.”
- 🏛 Ort: Quarantine Vault, dort das Rätsel *Two of You*

> “The vault is safe. The contents are not. Please close the door.”

**Phase 2: Specimens**  
Fünf verschiedene Monsterarten: erst schwächen (unter 30 % Leben), dann mit dem Würfel werfen.

- Ziel: *Capture 5 different kinds of monsters* (5) `capture`

> “Specimen filed under: screaming.”

**Phase 3: Control Group**  
Einen Spieler eines anderen Gottes treffen und 5 Sekunden in seiner Nähe bleiben, um seine Daten zu kopieren. Er sieht eine Warnung.

- Ziel: *Scan a follower of another god for 5 seconds* `scan_player`

> “Find a player who does not belong to me. Do not ask for consent. It skews the data.”

> **Geschafft:** “Analysis finished. They are mostly water and bad decisions. Use the Cage Crossbow to collect more.”

#### Arkhon 5: Daily Quest

`arkhon/daily_quest` · Mission, +10 Loyalität · Belohnung: **+10 Loyalität** · nach The Tutorial, wiederholbar mit Wartezeit

Die tägliche Aufgabe, wie in Solo Leveling. Auf Zeit. Wer sie nicht schafft, bekommt eine Strafe.

**Zeitlimit:** 20 Minuten für alle drei Phasen. Nicht geschafft: 5 Minuten Langsamkeit I und Schwäche I.

> **Angebot:** “[DAILY QUEST] has arrived. Failure will result in a penalty. The penalty is also daily.”

**Phase 1: Run**  
Zählt nur Laufen und Sprinten, kein Reiten und keine Elytra.

- Ziel: *Run 2000 blocks* (2000) `travel`

> “Run. I am measuring.”

**Phase 2: Fight**  
Beliebige Monster.

- Ziel: *Defeat monsters* (25) `kill`

> “Continue. Your heart rate is entertaining.”

**Phase 3: Report**  
Rechtzeitig zurück an einen Checkpoint oder den Altar.

- Ziel: *Report at a Checkpoint before time runs out* `activate`
- 🏛 Ort: Checkpoint, dort das Rätsel *Boot Sequence*

> “Return before the timer does.”

🧩 **Rätselfrage am Altar** (jedes Mal eine andere). Richtig: 5 Minuten mehr Zeit. Falsch: 2 Minuten weniger.

- “The more of them you take, the more you leave behind. What are they?” **Steps** / Screenshots / Regrets
- “2, 3, 5, 8, 13. State the next value.” 18 / **21** / 26
- “What belongs to you, but other players use it more than you do?” Your chest / **Your name** / Your bed
- “I have cities without houses, forests without trees and water without fish. What am I?” **A map** / A bug / The Unfinished City

> **Geschafft:** “[DAILY QUEST] complete. You are now slightly less replaceable.”

#### Arkhon 6: Administrator Rights

`arkhon/divine_trial` · Prüfung, +15 Loyalität · Belohnung: **3 Shard Stealer** · ab 80 Loyalität (Chosen)

Arkhon gibt dir kurz die Rechte, die sonst nur er hat. Damit darfst du anderen ihre Waffen nehmen.

> **Angebot:** “You obey, you improve, you return. Statistically suspicious. I will test you for administrator rights.”

**Phase 1: Permissions**  
Je ein Token liegt am Rand des Landes jedes Gottes, auch bei Arkhon selbst. Man muss also zu den Tempeln der anderen.

- Ziel: *Collect a Permission Token near each god's temple* (3) `collect`

> “Three signatures are required. Two of them will hate you.”

**Phase 2: Login**  
Die Token kommen in die drei Säulen im Server Room. Dabei geht die Meldung an alle: „%s requests administrator rights“.

- Ziel: *Insert the tokens in the Server Room* (3) `offer`
- 🧩 Rätsel: “A thousand eyes that blink, and not one of them sees. I remember everything and understand nothing.”  
  Lösung: Server Room. Späterer Hinweis: “Dig. It is always cold down there, and it hums.”
- 🏛 Ort: Server Room, dort das Rätsel *Lights Out*

> “Request received. The whole server has been notified. For transparency.”

**Phase 3: Ban Wave**  
Arena im Monolithen: System-Monster in drei Wellen, dazwischen Laserlinien am Boden.

- Ziel: *Survive the Ban Wave for 3 minutes* (180 s) `survive`

> “Ban Wave started. Please avoid being banned.”

> **Geschafft:** “Rights granted. Three Shard Stealers have been added to your account. Their weapons are now editable.”

#### Arkhon 7: Worldsmith Protocol

`arkhon/op_trial` · Prüfung, +15 Loyalität · Belohnung: **Worldsmith Hammer** · solange niemand die OP-Waffe besitzt

Du baust das Werkzeug nach, mit dem Arkhon die Welt gebaut hat. Ab Phase 3 bist du Kandidat und jeder weiß, wo du bist.

> **Angebot:** “[HIDDEN QUEST] Worldsmith Protocol. I built the world with one tool. It is unassigned. This is either your moment or your end.”

**Phase 1: Source**  
Vier Source Blocks: tief unten (unter Y -40), im Nether, auf dem Meeresgrund und im End. Jeder leuchtet und summt.

- Ziel: *Find Source Blocks: deep, Nether, ocean, End* (4) `collect`
- 🧩 Rätsel: “One where the stone turns dark. One where water cannot stay. One beneath a roof of waves. One where falling never ends.”  
  Lösung: tief im Tiefenschiefer, im Nether, im Meer, im End. Späterer Hinweis: “Deep below. The Nether. The ocean floor. The End.”

> “Every world has four corners. I hid them where you would complain.”

**Phase 2: Compile**  
Am Bauplatz der Unfinished City werden die vier Blöcke zum Kernel zusammengesetzt. Dauert 60 Sekunden, weithin sichtbarer Lichtstrahl.

- Ziel: *Place the Source Blocks in the Unfinished City* (4) `offer`
- Ziel: *Protect the Kernel while it compiles* (60 s) `survive`
- 🏛 Ort: Unfinished City, dort das Rätsel *Missing Textures*

> “Compiling. Do not turn off the player.”

**Phase 3: Deploy**  
Kandidat! Name und Ort gehen an alle. Der Kernel muss zu Fuß zum Monolithen: kein Teleport, keine Perle, keine Elytra.

- Ziel: *Carry the Kernel to the throne of the Monolith* `carry`
- Ziel: *Hold the throne while it installs* (120 s) `survive`

> “[SERVER MESSAGE] A candidate exists. Everyone can see you now. Walk faster.”

> **Geschafft:** “Installation complete. There is one Worldsmith Hammer, and one of you. Build something. Or someone will unbuild you.”

#### Arkhon 8: Process Terminated

`arkhon/op_killer` · normale Quest, +5 Loyalität · Belohnung: **Recht auf die letzte Prüfung** · nach dem Töten des Kandidaten

Du hast den Kandidaten getötet. Arkhon will wissen, ob du besser bist oder nur schneller.

> **Angebot:** “You ended my candidate. I had already printed the certificate. Explain yourself with results.”

**Phase 1: Evidence**  
Der getötete Kandidat hinterlässt einen Corrupted Save. Er liegt bereits bei dir.

- Ziel: *Keep the Corrupted Save of the fallen candidate* `collect`

> “This file still contains their last thought. It was about you.”

**Phase 2: Clean Up**  
Der Corrupted Save wird im Reinigungsraum des Quarantine Vault gereinigt.

- Ziel: *Clean the save in a Quarantine Vault* `offer`
- 🧩 Rätsel: “Bring me something dirty and I return it empty. I wash without water.”  
  Lösung: Reinigungsraum im Quarantine Vault. Späterer Hinweis: “You have seen a round room behind eight cells.”
- 🏛 Ort: Quarantine Vault, dort das Rätsel *Two of You*

> “Cleaning. Removing: fear, hope, 2 coordinates.”

**Phase 3: Backup**  
Arkhon spielt die Sicherung ab: ein Boss mit dem Aussehen des getöteten Kandidaten, in der Arena.

- Ziel: *Defeat the Backup* `kill`

> “I restored your victim. They would like a word.”

> **Geschafft:** “Result confirmed. You are not a bug. You are a feature. The final trial is open to you.”

#### Arkhon 9: Root Access

`arkhon/op_final` · Prüfung, +15 Loyalität · Belohnung: **Worldsmith Hammer** · nach Process Terminated

Das große Rennen. Ab Phase 2 dürfen alle mitmachen, die je die OP-Quest hatten.

> **Angebot:** “Final trial: Root Access. No respawn advice will be given.”

**Phase 1: Ascent**  
Vom Raum unter dem Monolithen über die große Treppe bis nach oben, ohne zu sterben. Sterben: zurück nach unten.

- Ziel: *Climb from the Error chamber to the roof without dying* `reach`

> “Elevator status: removed for dramatic reasons.”

**Phase 2: Root Keys**  
Meldung an alle. Drei Root Keys erscheinen an zufälligen Orten, höchstens 600 Blöcke vom Monolithen. Wer stirbt, verliert seine Schlüssel an den Boden.

- Ziel: *Collect 3 Root Keys* (3) `collect`
- 🧩 Rätsel: “Key 1: X = 12 × 14 + 8. Z = 900 / 3 - 41. Y is your problem.”  
  Lösung: Koordinaten ausrechnen (Zahlen werden je Schlüssel neu erzeugt; hier X 176, Z 259). Späterer Hinweis: “Use a calculator. I am one.”

> “[SERVER MESSAGE] Root Access is contested. May the least average player win.”

**Phase 3: The Throne**  
Zwei Minuten auf dem Thron stehen. Steht ein anderer Teilnehmer mit drei Schlüsseln daneben, stoppt die Zeit.

- Ziel: *Hold the throne with 3 Root Keys* (120 s) `survive`

> “Sit. Let them come. This is what power looks like from inside.”

> **Geschafft:** “Root access granted. The Worldsmith Hammer accepts you. I will pretend this was my plan.”

#### Arkhon 10: Restore Point

`arkhon/op_degraded` · normale Quest, +5 Loyalität · Belohnung: **Cracked Worldsmith Hammer** · nach einem verlorenen OP-Versuch, wiederholbar

Die Trostprüfung für gescheiterte Kandidaten. Keine zweite Chance auf die OP-Waffe, aber eine schwache Kopie.

> **Angebot:** “You failed. I keep a folder for that. There is still something to recover in it.”

**Phase 1: Crash Site**  
Zurück an den Ort, an dem du als Kandidat gestorben bist.

- Ziel: *Return to the place where you fell* `reach`
- 🧩 Rätsel: “Name the one place you have visited and never left on foot.”  
  Lösung: der Ort, an dem du gestorben bist. Späterer Hinweis: “You were carried out. Metaphorically.”

> “You died here. The grass looks better than you did.”

**Phase 2: Lost Bytes**  
Rund um den Todesort (60 Blöcke) liegen Lost Bytes, nur für dich sichtbar.

- Ziel: *Gather your Lost Bytes* (5) `collect`

> “Recovered: 5 pieces of you. Missing: judgement.”

**Phase 3: Restore**  
Am Checkpoint einspielen.

- Ziel: *Restore the bytes at a Checkpoint* (5) `offer`
- 🏛 Ort: Checkpoint, dort das Rätsel *Boot Sequence*

> “Restoring. Some quality loss is expected.”

> **Geschafft:** “Restored at 34%. Here is a cracked copy of the hammer. Do not show it to the original.”

### Dialoge von Arkhon

| Am Altar, je nach Loyalität | Begrüßung |
|---|---|
| Chosen (80–100) | “Welcome back, administrator candidate. Your queue position is: first.” |
| Loyal (60–79) | “Player recognised. Performance: above average. Average is low. What do you need?” |
| Neutral (40–59) | “Connection established. State your request.” |
| Distrusted und Traitor (1–39) | “Your account shows unusual behaviour. Speak carefully.” |
| Exiled (0) | “Access denied. I am only talking to you because the door has no lock.” |

| Spieler sagt / Situation | Antwort |
|---|---|
| I want to serve you. | “Service is not a feeling. It is a list of finished tasks. Yours is short.” |
| I want your power. | “Power is a reward. Rewards have requirements. Requirements have monsters.” |
| I want nothing from you. | “Then you are the first honest player today. Goodbye.” |
| Not now. (Quest abgelehnt) | “Declined. The offer remains. So does your weakness.” |
| I want to give up my trial. | “Quest abandoned. I will tell nobody. I will simply write it down.” |
| Quest-Angebot an Anhänger anderer Götter | “[WARNING] Accepting this quest will anger your own god. I consider that a bonus. Continue?” |
| alle Quests erledigt | “No new quests. You have reached the end of my patience content.” |

| Auslöser | Text (bei mehreren zufällig) |
|---|---|
| Erster Besuch im Tempel | “New player detected. Welcome to the only building in this world that was planned.” |
| Anhänger eines anderen Gottes am Altar | “You belong to another god. I can tell. Your data is sorted by feelings.”<br>“Guest account recognised. You may look. You may not touch. You may envy.” |
| Quest angenommen | “[QUEST] accepted. Good luck is not included.”<br>“Recorded. Walking away now would be logged.” |
| Quest geschafft | “[QUEST] complete. Loyalty increased. Pride is optional.”<br>“Result within tolerance. That was a compliment.” |
| Quest gescheitert | “[QUEST] failed. I have lowered my expectations to save memory.”<br>“Failure logged. Try again with different decisions.” |
| OP-Quest begonnen | “[HIDDEN QUEST] active. From now on, other players are obstacles with names.” |
| Waffe erhalten | “Item bound to your account. Read the description. Nobody ever reads the description.” |
| Waffe verloren | “Item removed. You were warned in a text you skipped.” |
| Verrat | “You completed work for another god. I have added this to your permanent record. It is the first page.” |
| Loyalität steigt | “Loyalty: rising. I have moved you up one list.”<br>“Efficiency improved. Continue being useful.” |
| Loyalität fällt | “Loyalty: falling. Correct your behaviour or I will correct your status.” |
| Kopfgeld auf dich | “[BOUNTY] issued. Target: you. My players have received your coordinates. Enjoy the event.” |
| Stufe Chosen erreicht | “Status: Chosen. Your weapons now recover faster. I dislike waiting, and now you represent me.” |

### Strukturen von Arkhon

#### Checkpoint

`checkpoint` · 9×12×9 Blöcke · überall, häufig (etwa alle 400 Blöcke)

Schwarze Bodenplatte mit einem schmalen, schwebenden Monolithen und blauem Lichtring. Eingeschaltet steigt ein dünner Strahl auf.

**Wofür:** Terminal zum Einschalten

🧩 **Rätsel „Boot Sequence“** mit Sequence Tile  
Vier Bodenplatten rund um den Monolithen leuchten in einer Reihenfolge auf. Nachlaufen. Jede Runde wird um eine Platte länger, von 3 bis 6.  
*Fehler: kleiner Rückstoß und neue Reihenfolge.*

> **Hinweis:** “Input does not match output. The problem is the input.”

Bauvorlage: `small save point: flat black stone platform, one floating thin black slab above a glowing blue ring on the floor, very simple, no decoration`

#### Signal Tower

`signal_tower` · 15×45×15 Blöcke · Ebene und Hügel, selten (mindestens 3 rund um den Monolithen)

Schlanker schwarzer Turm, oben offen mit drei schwebenden Ringen. Innen eine Leiter und zwei kleine Plattformen zum Verteidigen.

**Wofür:** Schaltkasten oben auf der Plattform

🧩 **Rätsel „Signal Routing“** mit Circuit Tile  
Auf jeder der drei Ebenen hängt eine Wand aus 5×5 drehbaren Leitungsplatten. Rechtsklick dreht sie. Der Strom muss von unten bis nach oben fließen.  
*Kein Schaden, aber eine offene Leitung schlägt Funken und lockt nach 60 Sekunden Monster an.*

> **Hinweis:** “Electricity is lazy. Give it exactly one way.”

Bauvorlage: `slim black signal tower 45 blocks tall, smooth deepslate and black concrete, three floating rings at the top, ladder inside, two defense platforms, thin blue light lines`

#### Quarantine Vault

`quarantine_vault` · 31×18×31 Blöcke · unterirdisch, Eingang an der Oberfläche

Bunker mit Schleuse, Gang und acht Glaszellen. In einigen Zellen ist etwas ausgebrochen. Hinten der Reinigungsraum.

**Wofür:** Würfelspender, Reinigungsraum

🧩 **Rätsel „Two of You“** mit Echo Pad, Echo Drone  
Die Schleuse braucht zwei Personen. Auf dem Echo Pad nimmt eine Drohne 10 Sekunden deiner Bewegung auf und läuft sie danach immer wieder ab. So hält sie Platten gedrückt, während du durchgehst. Drei Räume, im letzten braucht man zwei Aufnahmen.  
*Wird die Drohne eingeklemmt, beginnt der Raum neu.*

> **Hinweis:** “The vault requires teamwork. Please bring yourself twice.”

Bauvorlage: `underground containment bunker, black concrete and light gray walls, airlock entrance, central corridor, eight glass cells with blue light, two cells broken open, round cleaning chamber at the end`

#### Server Room

`server_room` · 41×20×25 Blöcke · tief unter der Erde, 1 bis 2 pro Welt

Lange, dunkle Halle mit Reihen schwarzer Blöcke, in denen blaue Punkte blinken. Am Ende drei Säulen im Halbkreis.

**Wofür:** drei Säulen für die Permission Tokens

🧩 **Rätsel „Lights Out“** mit Server Rack  
Eine Wand aus 4×4 Server Racks. Wer eines berührt, schaltet es und seine Nachbarn um. Alle müssen blau leuchten, dann öffnen sich die drei Säulen.  
*Nach 40 Zügen wird die Wand neu gemischt. Sie ist immer lösbar, weil das Spiel sie rückwärts aus der Lösung erzeugt.*

> **Hinweis:** “Every switch touches its neighbours. That is called society.”

Bauvorlage: `long dark hall with rows of identical black server monoliths with small blue lights, reflective black floor, three pillars in a half circle at the end`

#### Unfinished City

`unfinished_city` · 64×50×64 Blöcke · Ebene oder Wüste, 1 pro Welt

Eine Stadt, die Arkhon nie fertig geladen hat: Häuser ohne Rückwand, schwebende Blöcke, ein Viertel nur als Gitterlinien. In der Mitte der Bauplatz.

**Wofür:** Ofen (Overclock), Bauplatz (Worldsmith Protocol)

🧩 **Rätsel „Missing Textures“** mit Phase Block, Phase Switch  
Weiße und blaue Blöcke sind abwechselnd fest oder nur Gitterlinien. Jeder Phase Switch tauscht sie. Ein Kletterweg durch halbe Häuser bis zum Bauplatz, einmal muss im Sprung umgeschaltet werden.  
*Wer fällt, landet in einem Auffangnetz am Anfang.*

> **Hinweis:** “The floor is loading. Please jump anyway.”

Bauvorlage: `unfinished city district 64x64, clean modern houses in white and gray, some missing walls, some only as blue wireframe outlines, floating blocks above, central square construction platform in black, one industrial furnace hall`

### Items von Arkhon

| Item | Text am Item | Woher | Besonderheit | Bauvorlage |
|---|---|---|---|---|
| **Data Cube**<br>`data_cube` | Solidified information. It hums when you lie. | System-Monster am Monolithen | stapelbar, Zutat | small floating dark navy cube with thin glowing cyan circuit lines, one corner breaking into pixels |
| **Access Key**<br>`access_key` | Opens one thing. Arkhon decides which. | aus 6 Data Cubes hergestellt | schaltet Checkpoints ein, wird verbraucht | futuristic key card shaped like a thin black monolith with a bright blue edge light and a small notch |
| **Patch Kit**<br>`patch_kit` | Fixes everything except the cause. | aus Data Cubes, Kupfer und Redstone hergestellt | repariert Signal Towers, wird verbraucht | small black toolbox, half open, blue light and tiny floating pixels coming out |
| **Overheated Core**<br>`overheated_core` | Do not hold. You are holding it. | Nether, in der Nähe von Magma | verletzt den Träger leicht, nicht in Kisten lagerbar | cracked black sphere with blue-white energy inside and orange heat glowing through the cracks |
| **Capture Cube**<br>`capture_cube` | Return in original condition. | Quarantine Vault | wird auf geschwächte Monster geworfen; gefüllt zeigt er das Monster als Text | transparent glass cube with black metal edges and a blue scanning light plane inside, empty |
| **Permission Token**<br>`permission_token` | Signed by a god who did not read it. | ein Stück am Rand jedes Götterlandes | für Administrator Rights | flat octagonal black coin with a glowing white check mark, rim light in blue |
| **Source Block**<br>`source_block` | One of the four corners of the world. | je eines tief unten, im Nether, im Meer, im End | leuchtet, trägt sich einzeln | perfect white cube with razor thin blue grid lines, emitting soft light, a smaller cube visible inside |
| **Kernel**<br>`kernel` | Everything, compressed. | in der Unfinished City zusammengesetzt | nur vom Kandidaten tragbar; kein Teleport, fällt beim Tod | miniature System Core: crossing blue crystal shards with bright edges around a white burst, held in a thin black frame |
| **Corrupted Save**<br>`corrupted_save` | %s was here. | fällt beim Tod des Kandidaten an den Täter | trägt den Namen des Opfers | old black memory cartridge, label scratched, red-violet glitch pixels leaking out of one side |
| **Root Key**<br>`root_key` | There are three. You have one problem. | erscheint im Rennen an zufälligen Orten | fällt beim Tod, leuchtet durch Wände | tall ornate key made of white light and black stone, bit shaped like a circuit tree |
| **Lost Byte**<br>`lost_byte` | Part of your last attempt. | rund um den eigenen Todesort | nur für den Besitzer sichtbar | tiny flickering blue pixel cluster forming an incomplete heart |
| **Cracked Worldsmith Hammer**<br>`cracked_worldsmith_hammer` | Version 0.34. Unsupported. | Belohnung von Restore Point | nur die schwache Fähigkeit Pillar, doppelte Wartezeit, keine Shards | same shape as the existing Worldsmith Hammer but broken: missing corner, dim light, cracks with blue glow |

### Bosse von Arkhon

| Boss | Grundlage | Leben | Kampf |
|---|---|---|---|
| **The Error**<br>`the_error` | Enderman (Größe 1,3) | 120 | kurze Sprünge, wirft flackernde Blöcke, bei halbem Leben teilt er sich für 10 s in drei Trugbilder |
| **Backup of %s**<br>`the_backup` | Spielerfigur mit dem Aussehen des Kandidaten | 160 | kämpft mit Schwert und Schild, alle 25 % Leben spult er 3 Sekunden zurück |

---

## Das gemeinsame Geheimnis

**The Unwritten Line**. Ein verstecktes Rätsel ohne Eintrag in der Quest-Leiste. Es verrät, wie die Geheimnisse der drei Götter zusammenhängen. Lösbar nur, wenn Anhänger von allen drei Göttern zusammenarbeiten. Damit ist es der einzige Moment, in dem Frieden sich lohnt.

1. **Der Riss:** In jeder der 15 Strukturen ist irgendwo ein violettes Zeichen versteckt, das dort nicht hingehört. Wer fünf eines Gottes findet, bekommt eine Zeile.

   > Arkhon: “LINE 0: not written by me.”  Veyron: “I was first. I was being watched.”  Nytheris: “I only wanted to see who would turn on the light.”

2. **Drei Stimmen:** Drei Anhänger verschiedener Götter stellen sich gleichzeitig, jeder im eigenen Tempel, vor den Altar und sagen dort die Zeile eines anderen Gottes. Zeitfenster: 30 Sekunden.

   > All three at once: “Stop. Who told you that?”

3. **Die Zeile:** Für zehn Sekunden sehen alle Spieler denselben Himmel: halb Sonne, halb Auge, mit System-Schrift darüber. Danach sprechen die drei Götter zum ersten Mal miteinander.

   > Veyron: “You were there.”  Nytheris: “I was cold.”  Arkhon: “Emotion detected. Not mine. Probably.”

**Belohnung:** Die drei bekommen den Titel The Ones Who Asked und je einen Shard Stealer. Einmal pro Runde für den ganzen Server.

## Rätsel-Blöcke und -Wesen

| Teil | Art | Kann | Wo | Bauvorlage |
|---|---|---|---|---|
| **Sequence Tile**<br>`sequence_tile` | Block | leuchtet auf Befehl, merkt Betreten | Checkpoint | flat black floor tile with a glowing cyan symbol, four variants: ring, cross, triangle, bar; dark and lit state |
| **Circuit Tile**<br>`circuit_tile` | Block | vier Richtungen, drehbar; gerade, Ecke, T-Stück | Signal Tower | black wall panel with a recessed blue light channel, straight, corner and T variant, unlit and lit state |
| **Echo Pad**<br>`echo_pad` | Block | startet und beendet die Aufnahme | Quarantine Vault | round black floor pad with a blue recording dot and a thin light ring |
| **Echo Drone**<br>`echo_drone` | Wesen | läuft eine Aufnahme ab, drückt Platten, unverwundbar | Quarantine Vault | small floating black cube drone with one round cyan eye and four tiny pixel thrusters |
| **Server Rack**<br>`server_rack` | Block | an oder aus, schaltet Nachbarn um | Server Room | black server rack block with rows of tiny lights, off state red dots, on state blue glowing lines |
| **Phase Block**<br>`phase_block` | Block | zwei Farben, fest oder durchlässig je nach Zustand | Unfinished City | clean white or blue cube in solid state, thin glowing wireframe outline in ghost state |
| **Phase Switch**<br>`phase_switch` | Block | tauscht feste und durchlässige Blöcke für den Spieler | Unfinished City | half white half blue floating button cube on a small black stand |
| **Sun Pillar**<br>`sun_pillar` | Block (3 hoch) | drehbar, lässt Licht durch einen Schlitz | Sunwell | broken sandstone pillar, three blocks tall, narrow vertical slit through the middle, golden ring at the base |
| **Sun Mirror**<br>`sun_mirror` | Block | drehbar in 8 Richtungen, lenkt den Strahl, tragbar | Forgotten Chapel | round polished bronze mirror on a small sandstone stand, golden rim with rays |
| **Light Lens**<br>`light_lens` | Block | teilt einen Strahl in zwei | Forgotten Chapel | large clear crystal lens in a bronze frame, faint rainbow edge |
| **Painted Slab**<br>`painted_slab` | Block | tragbar, 8 Bilder, rastet in die Wand ein | Hunter's Cairn | rough stone slab with a primitive ochre and gold cave painting, eight motifs of one hunt |
| **Bone Scale**<br>`bone_scale` | Block (groß) | neigt sich nach dem Gewicht beider Seiten | Titan Graveyard | huge balance scale made of curved ribs, two flat bone bowls hanging on golden chains |
| **Fossil Piece**<br>`fossil_piece` | Block | sieben Formen mit geheimem Gewicht | Titan Graveyard | seven different stone fossils: shell, claw, vertebra, tooth, fern, egg, horn |
| **Hour Ring**<br>`hour_ring` | Block (groß) | drei ineinanderliegende drehbare Ringe, 12 Bilder | Broken Sundial | large flat white stone ring with twelve engraved golden pictures such as wolf, bread, owl, bell |
| **Reflection Door**<br>`reflection_door` | Block (Tür) | Spiegelbild zeigt einen anderen Zustand als die echte Tür | Mirror Shrine | leaning free standing dark stone door frame with an old black wooden door and violet light in the cracks |
| **Whisper Bell**<br>`whisper_bell` | Block | fünf Töne, fünf Farben | Fog Lighthouse | small weathered bronze bell hanging from a crooked black post, violet runes, colored glow inside |
| **Memory Lantern**<br>`memory_lantern` | Block | aus, an, falsch | Lantern Garden | small hanging lantern of dark metal and violet glass, unlit and lit state with a tiny star inside |
| **Guide Moth**<br>`guide_moth` | Wesen | fliegt eine Strecke ab, hinterlässt kurz Lichtstaub | Lantern Garden | large bright moth with pale blue glowing wings and eye patterns, dust trail |
| **Watcher Statue**<br>`watcher_statue` | Wesen | bewegt sich nur, wenn niemand hinsieht | Hall of Doors | tall thin robed stone statue without a face, hands covering where the eyes would be |
| **Blinking Door**<br>`blinking_door` | Block (Tür) | nur offen, wenn kein Spieler hinsieht | Hall of Doors | plain white wooden door with a closed eye carved into the center; the eye is open when the door is shut |
| **Whispering Book**<br>`whispering_book` | Block | nennt beim Anklicken einen Buchstaben oder eine Lüge | Nameless Archive | single blank book sticking out of a dark shelf, faint violet glow between the pages |
| **Letter Dial**<br>`letter_dial` | Block | Drehscheibe A bis Z | Nameless Archive | round dark brass dial with engraved letters and a violet glowing pointer |

## Was das Spiel dafür neu können muss

| Zieltyp | Bedeutung | Stand | Gebraucht |
|---|---|---|---|
| `kill` | Kreatur oder Boss besiegen | teilweise | 11× |
| `collect` | Gegenstand besitzen | neu | 29× |
| `offer` | Gegenstand an einem Block abgeben | neu | 12× |
| `activate` | Block einer Struktur benutzen | neu | 9× |
| `reach` | Ort oder Struktur betreten | neu | 13× |
| `survive` | Sekunden in einem Bereich durchhalten | neu | 15× |
| `carry` | Gegenstand an einen Ort tragen, ohne zu sterben | neu | 5× |
| `kill_player` | Spieler eines anderen Gottes besiegen (derselbe zählt erst nach 10 Minuten wieder) | neu | 4× |
| `travel` | Strecke zu Fuß | neu | 1× |
| `kneel` | Sekunden schleichen an einem Ort | neu | 2× |
| `open_sky` | Sekunden unter freiem Himmel | neu | 1× |
| `capture` | geschwächte Kreatur einfangen | neu | 1× |
| `scan_player` | Sekunden nah bei einem fremden Spieler bleiben | neu | 1× |
| `gaze` | Spieler unbemerkt ansehen | neu | 1× |
| `gaze_eye` | Blick auf das Auge halten | neu | 1× |
| `deliver` | Gegenstand einem Spieler übergeben | neu | 1× |

Dazu: Rätseltexte mit Hinweisen in der Quest-Leiste, ein Satz des Gottes zu jeder Phase, mehrere Zufallstexte pro Auslöser, Begrüßung nach Loyalität, Wartezeit für Missionen, Quest-Items, die beim Tod fallen und nicht in Kisten passen (wie die Shards), Bosse und Schutz der Strukturen wie bei den Tempeln.

## Reihenfolge zum Bauen

1. **Grundlage:** Altar, Ritual-Altar und Portal in die drei Tempel setzen. Ohne Altar kann niemand eine Quest annehmen.
2. **Alle Dialoge einsetzen.** Braucht keine neuen Modelle und macht sofort viel aus.
3. **Die häufigsten Zieltypen bauen:** sammeln, abgeben, benutzen, erreichen, durchhalten, tragen. Dazu Rätseltexte in der Quest-Leiste.
4. **Ein kompletter Durchstich mit Arkhons „The Tutorial“:** Data Cube, Access Key, Checkpoint mit Boot Sequence, The Error. Dann spielen und beurteilen, bevor mehr entsteht.
5. **Die Einstiegsquests von Veyron und Nytheris** (Sunwell, Forgotten Chapel, Mirror Shrine).
6. **Waffenquests und Missionen**, immer eine Struktur nach der anderen: Bau, Rätsel-Blöcke, Items, Quest.
7. **Göttliche Prüfungen**, danach die **OP-Kette** mit Kandidat, Killer und Rennen.
8. **Das gemeinsame Geheimnis** als Letztes.

Jedes Item, jede Struktur und jedes Rätsel-Teil hat oben eine englische Bauvorlage, die man einzeln zum Erzeugen verwenden kann.

## Entscheidungen für dich

Ich habe überall etwas eingesetzt, damit das Storyboard vollständig ist. Bei diesen Punkten solltest du einmal Ja oder Nein sagen:

- [ ] **Gesprungene OP-Waffen:** Gescheiterte Kandidaten bekommen eine Kopie mit nur der schwachen Fähigkeit und doppelter Wartezeit. Bisher war offen, was sie bekommen.
- [ ] **Vier neue Quests pro Gott:** drei für die übrigen Waffen und eine wiederholbare Mission.
- [ ] **Spieler besiegen als Ziel:** kommt in 4 von 30 Quests vor, immer nur gegen Anhänger anderer Götter.
- [ ] **Mission wiederholbar:** Vorschlag alle 2 Stunden, sonst steigt die Loyalität zu schnell.
- [ ] **OP-Kandidaten zu Fuß:** kein Teleport, keine Perle, keine Elytra beim letzten Weg. Macht die Jagd fair und spannend.
