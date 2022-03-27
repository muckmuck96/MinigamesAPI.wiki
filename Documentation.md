# Elements
## Introduction

In the Elements section you can find several classes, which provides from utilities to key features of a minigame all you need to build one.

### 1. Countdown (abstract)
Override the protected methods to gather customized Countdown implementations.

```java
/*
 * Constructor
 * - timerStep = cycle all X steps in ticks (20 = 1 second)
 * - durcation = countdown last time in seconds
 */
public Countdown(long timerStep, int duration);
```

```java
// Standard methods

/*
 * Start countdown
 * - minigame = instance of current minigame
 * - time = overrides duration of constructor
*/
public void start(Minigame minigame);
public void start(Minigame minigame, int time);

/*
 * Executed at countdown started
 * - minigame = instance of current minigame
 * - duration = duration of countdown in seconds
*/
protected void firstTick(Minigame minigame, int duration);

/*
 * Executed at each step of the countdown
 * - minigame = instance of current minigame
 * - numberOfStep = current time last in seconds
*/
protected abstract void tick(Minigame minigame, int numberOfStep);

/*
 * Executed after countdown is stopped
 * minigame = instance of current minigame
 * duration = duration of countdown in seconds
*/
protected void performPostStopActions(Minigame minigame, int duration);

/*
 * Stop the countdown
*/
public void stop();
```

### 1.1 Standard Countdown (provided implementation of Countdown)
Uses 20 ticks (1 second) cycle step as default.

```java
/*
 * Constructor
 * - duration = countdown last time in seconds
 * - prefix = chat prefix for messages
 * - useXPBar = whether to use XP-Bar for countdown
 */
public StandardCountdown(int duration, String prefix);
public StandardCountdown(int duration, String prefix, boolean useXPBar);
```

```java
// Usage

StandardCountdown countdown = new StandardCountdown(10, "§aLobby"); // Countdown for 10 seconds
Minigame minigameInstance = ... // get your current minigame instance

/*
 * Starts the countdown and handles all the messaging,
 * until it stops and the next minigame state will be started!
 */
countdown.start(minigame);

// Use countdown.stop(); to interrupt the countdown

```