# Your Unity client knows too much: designing multiplayer so memory reading doesn't matter

*Independent anti-cheat research, with a focus on Windows internals and Unity/IL2CPP games. GitHub: github.com/jesterlyfella*

If a player's machine can see a piece of information, a determined player can read it. If their machine enforces a rule, a determined player can skip that rule. That isn't a flaw in Unity. It's how client software works. The question for a multiplayer team is not "how do we hide things?" but "how do we design the game so that what gets read or skipped doesn't matter?"

This post is for small studios and solo developers shipping Unity multiplayer games without a dedicated anti-cheat team. It covers what a client gives away, the design patterns that hold up, and a checklist you can act on this week. It contains no exploit details on purpose.

## 1. IL2CPP is not a security boundary

Unity's IL2CPP backend converts your C# into C++ and compiles it to native code. Teams often assume this makes the game hard to inspect. It makes it harder than Mono, and that's all.

- The build still ships metadata that describes your types, fields and methods.
- The game still has to run on the player's CPU, so its state has to exist in the player's memory.
- Obfuscation and packing raise the cost of analysis. They don't change what's possible.

So treat client protection as a speed bump that makes attacks more expensive, never as the thing keeping your game fair.

## 2. What a client gives away

It helps to sort exposure into four categories, because each has a different fix.

**State the client holds.** Health, ammo, cooldowns, resources, positions. If the client is the source of truth for these values, anyone who can change them changes the game.

**Rules the client enforces.** Fire rate, movement speed, damage numbers, build limits. If the only check is on the client, it can be skipped.

**Information the client receives but shouldn't need.** Positions of players behind walls, contents of closed containers, hidden objects. If the server sends it, it can be read, even if the game never displays it.

**Checks that run locally.** Any "is this player cheating?" test that runs only on the client can be disabled by the person it is checking.

## 3. Design patterns that hold up

### Authoritative server

The server owns state and decides what is valid. The client sends intent ("I want to fire", "I want to move here"), and the server decides the result. This single decision removes most of the categories above.

Examples of server-side validation:
- **Movement:** compare reported movement against the maximum speed and the map's geometry for the elapsed time.
- **Fire rate:** enforce weapon cooldowns on the server.
- **Line of sight:** confirm a hit was physically possible from where the shooter was.
- **Resources:** track ammo, currency and cooldowns on the server and refuse actions the player can't afford.

### Send only what the client needs

Interest management means the server only sends a client the information relevant to that player right now. If an enemy behind a wall isn't sent, it can't be read from memory. This is some of the best anti-cheat value per line of code in a multiplayer game.

### Server-side limits and statistics

Some cheating can't be proven by a single check but shows up in data: impossible accuracy, inhumanly consistent reaction times, resource totals that don't add up. Flag values outside human limits, then review the flags before acting.

### Telemetry you can investigate

Log what you'll need to explain a ban later: input timing, key state changes, position history, damage events. Keep it cheap, keep it for a limited time, and make it reviewable by a person.

## 4. Designing detections

A detection is only useful if you can trust it.

- **Low false positives first.** Banning an honest player costs more than missing a cheater. Prefer detections where legitimate play can't trigger them.
- **Evidence that survives review.** Each ban should come with a record a human could read and agree with.
- **Staged responses.** Flag, then restrict quietly, then ban in waves, so cheat authors learn less from each action.
- **Expect decay.** Signature-based checks lose value as soon as they're understood. Behavioral and server-side checks age better.

## 5. A worked example (a made-up game)

Imagine *Dustline*, a small top-down shooter where a pistol fires once every 400 ms and deals 20 damage.

**Version 1: the client decides.** The client checks its own timer, subtracts ammo locally, calculates the hit, and tells the server "I hit player B for 20". The server believes it.

Everything above is changeable on the client: fire rate, ammo, hit result, even the damage number. One memory edit changes the game.

**Version 2: the server decides.** The client says only "fire at angle θ at time t". The server then does this:

```
on FireRequest(player, angle, clientTime):
    if now - player.lastShotTime < 400ms: reject
    if player.ammo <= 0: reject
    player.lastShotTime = now
    player.ammo -= 1
    hit = raycast(player.position, angle)   // server's own position data
    if hit is a player:
        apply 20 damage on the server
    send results to relevant clients
```

Now the client can only ask. Cooldown, ammo, positions and damage all live on the server. A tampered client can still send requests, but it can't make the server accept impossible ones, and strange request patterns (too many, too accurate) can be flagged for review.

## 6. A checklist for a small studio

1. Decide which values are authoritative on the server, and write them down.
2. Move cooldowns, ammo, currency and damage calculation to the server.
3. Validate movement against speed limits and map geometry.
4. Stop sending information a client doesn't need (interest management).
5. Log enough to explain any ban to a human reviewer.
6. Add server-side flags for impossible statistics, and review them before banning.
7. Treat obfuscation and integrity checks as speed bumps, not defenses.
8. Stage your responses (flag, restrict, ban) and ban in waves.
9. Keep detection logic out of the client wherever you can.
10. Plan for decay: assume any single check has a limited lifespan.

## 7. Closing

Anti-cheat is not one tool. It's a design stance: assume the client is hostile, keep the important decisions on the server, and use detection to catch what design can't prevent. A small studio that does the first part well will be ahead of most.

I'm looking for junior roles in game security and anti-cheat (remote preferred, based in Portland, Oregon). If you're building something and want a second pair of eyes on its trust model, you can reach me on Discord at `@jesterlyfella` or on GitHub at github.com/jesterlyfella.
