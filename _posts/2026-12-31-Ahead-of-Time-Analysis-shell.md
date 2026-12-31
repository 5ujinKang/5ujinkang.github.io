---
date: 2026-12-31 00:00:00
layout: post
title: "Ahead-of-Time Analysis of Shell Program Effects"
subtitle: "SaSh: symbolic execution for shell script side effects"
description: "SaSh models shell commands and their filesystem effects to find dangerous behavior before execution."

category: library
tags:
  - paper-review
  - SOSP
  - "2026"

image: /assets/img/uploads/cat/42.jpg
optimized_image: /assets/img/uploads/cat/42.jpg
author: Sujin
paginate: true
---

# Background

## Why do we need ahead-of-time analysis?

Shell scripts operate on real files and directories in system administration, installers, and CI.
AI agents also use the shell as a tool. A script can keep running after a command fails, and an empty string produced by that failure can become part of a deletion target hundreds of lines later. 
Every step can follow the rules of the shell and still have an unintended effect.



## Prior Work

ShellCheck added a check for the relevant "syntax pattern" after the Steam incident.
In the paper's experiments, the latest version missed an equivalent bug when the trailing slash moved into the variable assignment.
To distinguish these cases, an analyzer needs to track which values the variable can take and which of those values can reach the deletion command.

---

# Goal

Find consequential shell script bugs before execution. SaSh checks for deletion of critical paths, dangerous word splitting, overwrites of unread data, commands guaranteed to fail, I/O mismatches, missing commands, variable and function reference errors, and control-flow bugs such as constant conditions and infinite loops (§3.1).

---

# Key Idea

**Represent inputs and the environment with symbolic values, then record the conditions and effects of each execution path.** For example, the initial value of `$PWD` is an unknown string. One symbolic state can represent many concrete inputs and filesystems that satisfy its accumulated constraints. At a branch, the interpreter adds the conditions for each outcome to its corresponding state. It then uses an SMT solver to check whether a path can occur and whether the safety assertions hold under its constraints (§3).

---

# Solution

## Optimistic symbolic execution

SaSh models a command as succeeding or failing as a whole. It explores failure when the exit status affects explicit control flow, such as `if`, `&&`, or `||`. In other contexts it assumes success. This keeps it from exploring a separate outcome for every subset of files a command might process successfully. For most checks, SaSh warns when the problem is unavoidable under the current path conditions. For irreversible effects such as critical-path deletion, it warns when the effect is possible (§3.2–3.3).

## Command specifications and the filesystem model

The symbolic interpreter implements shell built-ins directly. For external commands it selects a specification based on the form of the invocation. Each specification gives a usage assertion and two postconditions, one for success and one for failure. For example, the success postcondition for `rm` marks its target paths as deleted. An external command without a specification receives an empty specification, so SaSh cannot track that command's effects (§4.1).

The symbolic filesystem is a flat map keyed by path. Each entry tracks the kind of object (file, directory, or deleted) and whether it has been read. Writes and moves mark their destinations as unread. If a later command overwrites or deletes an unread destination, SaSh can flag potential data loss (§4.2).

## Abstract expansion

**Keep the information that is known and represent the unknown parts symbolically.** SaSh retains concrete strings when it can determine them. For a symbolic string, it tracks any known prefix and suffix and the range of fields the string can split into (§5).

- **Parameter expansion.** SaSh reuses the variable's existing symbolic value. If the variable has no binding, it creates a fresh unknown and reuses it on subsequent references. Expansions that can select a default value fork the state and add constraints describing when each result applies.
- **Field splitting.** SaSh accounts for quoting and the separators in `IFS`. By retaining the prefix, suffix, and range of possible field counts, it can check whether expansion could split one word into several arguments and change the command's targets without enumerating every string.

In the Steam example, `&&` makes SaSh explore both outcomes of `cd`. On success, it equates `STEAMROOT` with the subshell's working directory. On failure, the command substitution produces no output, so the path condition includes `STEAMROOT = ""`. When this path reaches `rm`, the operand expands to entries directly under the root and the command's deletion effect violates the critical-path assertion. In the fixed script, the nonempty check prevents that path from reaching `rm` (§2).

## Finding more bugs in less time

- **Risk-directed exploration.** SaSh first takes one side of each conditional, favoring the branch with more commands whose specifications describe destructive effects. It scores commands that appear literally in the syntax tree before expansion. Regular symbolic execution follows.
- **State merging and assertion filtering.** SaSh merges states with equivalent modeled effects so it can analyze the rest of the script once. It filters assertions it can resolve from the current constraints before calling the solver.
- **Time budget allocation.** SaSh divides a fixed budget among risk-directed exploration, regular symbolic execution, and constraint solving so one stage cannot use all the available time (§6).

---

# Evaluation

- **Known bugs (§7.1–7.2).** SaSh found 97 of 116 bugs within one second and 115 within 60 seconds across 61 scripts. On the fixed versions, it emitted no warnings about the repaired bugs. ShellCheck issued related warnings for 42 bugs and retained seven of those warnings after the fixes. On 42 syntactically different variants of bugs ShellCheck had detected, SaSh found all 42 and ShellCheck found zero.
- **Effect of optimizations (§7.3).** Within 60 seconds, the base engine found 97 bugs, the optimistic engine without risk-directed exploration found 111, and full SaSh found 115. In Debian's debootstrap script, ordinary traversal spent its budget exploring argument parsing and missed the bug even with an hour available. Risk-directed exploration found it within 30 seconds.
- **New bugs (§7.4).** Over three weeks, the authors validated and reported 104 bugs across 50 open-source projects, including PyTorch, Kubernetes, vLLM, and the P4 Compiler. Project maintainers had accepted 27 fixes by the time of writing.
- **LLM comparison (§7.5).** Detection rates varied across both models and trials. They also dropped when the authors added explanatory comments that left program behavior unchanged.

---

# Thoughts & Questions

- **So optimization matters a lot.** With a fixed time budget, traversal order changes which bugs the analysis can reach. In debootstrap, prioritizing the destructive command lets SaSh reach it before argument parsing consumes the budget.
- **Benchmark contamination.** Public bug reports may have appeared in an LLM's training data. How much of its score on known bugs would carry over to previously unseen bugs?

- **More cleaner solution.** rollbackable File System / delaying output: because oracle is not complete. there still can be false positive.

- **New shell language is more restirvice amendable to formal verification**: that designed for formal varication

[Lazarek et al., SOSP 2026](https://doi.org/10.1145/3830418.3843861) · [SaSh artifact](https://github.com/atlas-brown/sash)
