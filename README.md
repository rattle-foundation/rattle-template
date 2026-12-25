# Rattle template

[![Prove](../../actions/workflows/prove.yml/badge.svg)](../../actions/workflows/prove.yml)

A small [Rattle](https://github.com/rattle-foundation/rattle) package whose proof is checked on every push. Make your own copy, change a function, and the badge above turns green when the code keeps its promise and red when it does not. It costs nothing, and it needs no secret and no setting.

Rattle looks like Rust. A function can carry a contract, `requires` and `ensures`, and `cargo-rattle prove` checks the contract for every input there is, not only for the ones a test tries.

## Three steps

1. **Use this template.** Click **Use this template**, then **Create a new repository**, and give it a name. That is all: the workflow comes with it. Open the **Actions** tab. The run `Prove` starts when you push. If you want to see it now, choose **Prove**, then **Run workflow**.

2. **Change the function.** Open `src/main.rt` in your browser and press the pencil. `midpoint` finds the number halfway between two numbers:

   ```rust
   a + (b - a) / 2
   ```

   Replace that line with the one that looks the same and is the first one that most people write:

   ```rust
   (a + b) / 2
   ```

   Commit it.

3. **Watch it refuse, then prove.** In a minute the run turns red and the badge with it. Open the run. Its summary starts with the numbers that break your code:

   > **Counterexample:** a = 2147483648, b = 2147483648

   Take them: `a + b` is more than a `u32` can hold, so the sum wraps around and the answer is wrong. A test with small numbers never finds this, and the proof does. The same line is a note on line 23 of the file, in the pull request or the commit. Change the line back, commit, and the run turns green. The summary then says **Proved**, with the number of steps and the time.

Now change `midpoint`, add a function of your own, and give it a contract.

## What is in it

| File | What it is |
|---|---|
| `src/main.rt` | `double`, which `cargo-rattle new` writes, and `midpoint`, a function with a contract and a test, then `main` |
| `Rattle.json` | The manifest of the package: its name, version and crates |
| `proofs/Lib.antt` | One line that turns on the default tactic, a program that tries to prove every goal your contracts leave open |
| `.github/workflows/prove.yml` | The workflow: get the code, install Rattle, prove, run the proved program |
| `licenses/` | The licenses to choose from. See below |

`prove.yml` has three steps that matter:

```yaml
- uses: actions/checkout@v7
- uses: rattle-foundation/setup-rattle@v1
- uses: rattle-foundation/setup-rattle/prove@v1
```

The second installs a release of Rattle and checks its sha256. The third runs `cargo-rattle prove` and writes the answer into the job's summary. [setup-rattle](https://github.com/rattle-foundation/setup-rattle) says what each one does and what you are trusting. In the file, the version of `actions/checkout` is a full commit, as GitHub advises.

## The test

`midpoint_examples` is a test. A test checks the examples you thought of, and the contract checks all of them, so keep both: the test shows what the contract is for.

What a test does in a Rattle package is not what it does in Rust, so here is what happens. `cargo-rattle prove` proves the test like every other function, and it does not run it. The examples sit in a function that the test and `main` both call, and the last step of the workflow runs the proved program, so the examples do run in every job. If an example is wrong, the program stops and the step is red; it prints nothing more, because the assertions of Rattle have no message outside code that is marked `#[unconfined]`. Tests that `cargo-rattle test` runs by themselves need a Bazel module.

## On your computer

You need Linux on x86-64 (Windows can build and run Rattle programs and cannot prove yet), Python 3.11 or newer, and a [download of Rattle](https://github.com/rattle-foundation/rattle/releases). Put its folder on your `PATH`, then, in your copy:

```sh
cargo-rattle prove
target/prove/bin/app
```

## Good to know

- **It proves on Linux only.** `ubuntu-latest` is right. Windows runners build and run Rattle programs and prove nothing, and `setup-rattle` says so on the run.
- **A run takes about a minute.** On a public repository it is free. On a private one it takes about two of the minutes that your plan includes, for each push.
- **Pull requests from a branch of your own repository are proved once**, by the push to that branch. Pull requests from forks are proved by the pull request. The workflow has no secrets, and the forks' code cannot reach any.
- **Pin the version.** `setup-rattle` installs the release that it was made for. Say `version: 0.1.0-preview.3` in the step to stay on one.
- **What "proved" means.** The checker is a program that is not itself verified, and a contract can say too little: a proof of a weak promise is a proof of a weak promise. Read your contracts. [The threat model](https://github.com/rattle-foundation/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what is covered. Rattle is a preview: do not rely on it for anything that matters yet.

## Choose your license

This repository has no `LICENSE` file on purpose: the license is yours to choose. `licenses/README.md` tells you how in three steps. The files that came with the template are released under MIT No Attribution (`licenses/THIS-TEMPLATE-MIT-0.txt`), so you can use them as you like.
