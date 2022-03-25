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

#### Default Implementation
### Standard Countdown

WIP