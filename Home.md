## Introduction
"Cloak" is a UCI-compliant chess engine written in C++. To play it, go to the [source code repository](https://github.com/zborffs/Cloak) and follow the instructions for downloading and installing it.

In this page, I shall give an overview of the engine's features, then give a high-level exposition of how it works.

### Engine Features
The engine plays at around 3000 ELO. The vanilla minimax search framework has been enhanced to include the following search features: (reorganize these into some sub tables or something)
- negamax
- transposition table
- principal variation search (pvs)
- aspiration window
- quiescence search
- static exchange evaluation (see)
- ...

The evaluation function implements:
- piece square tables
- pawn structure
    - isolated pawns
    - double/triple pawns
    - backward pawns
    - pawn chains
- mobility
- connectivity
- king safety

The source code repository contains C++ benchmarks as well as tools for optimizing evaluation parameters and running various sorts of automated tests.

### Current and Historical Status 
[Graph of Progress]
(caption)
(historical information)
The figure above depicts the progression of the chess engine's ELO score with each new feature compared against various other chess engines and human players.

current (or latest) LOS table etc.

[Table of progress for all test suites]
(caption)
(historical)
The figure above depicts the performance of the chess engine against various test suites.

current (or latest) histograms and success rates and stuff

## Search
The search algorithm is responsible for traversing the search tree as efficiently as possible. The search tree consists of nodes representing chess positions and edges connecting nodes representing chess moves. 

Ideally, one's goal would be to search the entire search tree, investigating every possible combination of moves, then use alpha-beta search to determine which move to make from the current position. Realistically, this is impossible, because the branching factor of the chess search tree is too large.

Instead, one has to limit the search depth so that the program returns actionable results. This creates a few problems. First, if the engine is no longer stopping at nodes witha a definitive winner and loser, as in the ideal case, then the engine must somehow quantify the relative strength of whatever position ends up being the leaf nodes of its search tree. This is what the evaluation function does. SEcond, the deeper the search, the more insight the engine has into the given position. Therefore, one would like to achieve as deep a search as possible, so that the engine plays better. This is where search algorithm enchanements come into play.

### Transposition Table
- statistics, benchmarks, pseudo-code

### Quiescence Search
- pseudo-code

### Pruning
- pseudo-code, benchmarks

### Move-Ordering
- pseudo-code, benchmarks

### Principal Variation Search (PVS)
- pseudo-code

## Evaluation


### Piece Square Tables

### Pawn Structure

### Mobility

### Connectivity

### King Safety

## Optimization
(sprinkle in images and code)
In this section, I'll describe the optimization problem and run through what techniques were employed to solve it and why.

I used <a href="asdf">c-chess-cli</a> to orchestrate regression tournaments and to generate the training data.

### Problem
The chess engine's evaluation function depends on roughly 400 variables representing things like the value of a queen or the penalty of having double pawns. Nominally, the goal is to tune those variables so that the engine plays optimally. In practice this means improving its winning percentage in automated chess tournaments against other engines.

The problem is difficult for multiple reasons. For one thing, the evaluaiton function has to score positions well for every conceivable position it could end up in. This means that tuning the evaluation function to optimize play over a given data set could be useless, if it means sacrificing the optimality of play for other positions not in the data set. Second, slight variations to evaluation parameters could have drastic effects on both the quality of the evaluation and the search depth. This might seem obvious and inconsequential at first, but it plays into the optimization approach and regression strategy that I used. Third, because the evaluation function is non-linear, the relationship between parameters is hard to discern. So manually tweaking parameters - even for the most prolific of chess players - would be useless. And fourth, the function's domain (chess positions) is discrete, and it depends on a combination of integer and floating-point parameters, which makes taking derivatives and satisfying boundary value constraints hard.

### Solution
The optimization appraoch I used is a variant of what is referred to as Texel Tuning.

A baseline regression test is performed by playing an automated chess tournament at various time controls against multiple engines until a statistically significant number of games have been played.

Then, the training data is generated by having the chess engine play roughly 65,000 games against itself at 1|0 time control. This generates on the order of 2 million chess positions, excluding opening book positions and positions in which the engine has found mate.

First we define the objective function. For each position in the data set, the engine performs a quiescence search. This will return a value in centipawns, which in turn is transformed by a sigmoid function into a floating-point number between 0 and 1, where 0.5 denotes a tie, 1 denotes a white win, and 0 denotes a black win.

Next, we must choose an optimization algorithm. Because of the non-linearity and discrete nature of the problem, I employed Nelder-Mead a derivative-free optimization algorithm. This entailed seeding the optimiztion algorithm with n+1 initial parameter vectors, where n denotes the number of parameters (remember roughly 400).

With the termination of the Nelder-Mead optimization algorithm, we have an updated parameter vector. After updating the engine to use those parameters, another regression test is performed. If the ELO of the updated engine exceeds that of the original engine, then the the new parameter set is chose. Otherwise, we reapply the same optimization algorithm seeded with different initial parameter vectors

## Reinforcement Learning
The engine makes use of temporal difference learning, more specifically TD-lambda, to learn the best opening book lines.

### Problem
The main differences between the optimization technique explicated above and this one are: (1) the technique above is applied offline, then the parameters are updated, remaining unchanged between games. This technique is applied online, and updates with every game the engine plays. (2) This technique employs a different optimization paradigm referred to as reinforcement learning. This learning paradigm has the benefits of not requiring a repository of training data and not necessitating a rigorous formulation of the optimization problem. Instead, all we do is define an algorithm for incrementally updating some parameters after getting feedback of how a previous solution performed against some metric.

### Solution
In the context of the opening book, every position in the opening book has a learning parameter that rouhgly denotes the probability of winning from the current position. When the engine is playing a game, it selects opening moves with high winning odds. After the game finishes, the outcome of the game is bubbled up through the opening book line as described by the TD-lambda algorithm, informing future games as to the relative winning percentage of the line that was just played.

