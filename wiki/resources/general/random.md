---
alias: random-resources
bot_article: |
  # Random Number Generation Resources

  An in-depth look at the random number engines in the C++ standard library, along with articles and alternative
  libraries for random number generation
---

# Random Number Generation Resources

This page goes into more depth on the random number engines provided by the C++ standard library. If you're new to
random number generation in C++, start with [Generating Random Numbers](/cpp-tutorial/random).

## Mersenne Twister

The name `mt19937` comes from the Mersenne prime $2^{19937} - 1$ that the Mersenne Twister (MT) algorithm is based on.
This is also the generator's period, the number of values it produces before the sequence repeats.

The main limitation of the MT engine is its large internal state of 624 `std::uint_fast32_t` values for `mt19937`
(around 2.5 to 5 KB depending on the platform). This makes MT less suitable than PRNGs with a smaller state for
multi-threaded applications where each thread needs its own engine.

## Linear Congruential Generator

A [linear congruential generator (LCG)](https://en.wikipedia.org/wiki/Linear_congruential_generator) is a very simple
PRNG with a small internal state.

The C++ standard library provides three predefined LCG-based engines:
[`minstd_rand0`](https://timsong-cpp.github.io/cppwp/n4868/rand.predef#lib:minstd_rand0) (minimal standard 0),
[`minstd_rand`](https://timsong-cpp.github.io/cppwp/n4868/rand.predef#lib:minstd_rand) (minimal standard) and
[`knuth_b`](https://timsong-cpp.github.io/cppwp/n4868/rand.predef#lib:knuth_b) (shuffled LCG). The state of
`minstd_rand0` and `minstd_rand` is a single `std::uint_fast32_t`, while `knuth_b` additionally stores a shuffle table
of 256 values.

The statistical quality of all three generators is not considered good by modern standards. LCGs are typically
considered fast, but `minstd_rand0` and `minstd_rand` are not necessarily faster than `mt19937` on modern hardware. The
`knuth_b` engine slightly improves the statistical properties of `minstd_rand0` by shuffling the generated sequence.

## Predefined Generators

| Name                    | Generator                           |
| ----------------------- | ----------------------------------- |
| `default_random_engine` | implementation-defined              |
| `minstd_rand0`          | linear congruential                 |
| `minstd_rand`           | linear congruential                 |
| `mt19937`               | Mersenne Twister                    |
| `mt19937_64`            | Mersenne Twister                    |
| `ranlux24`              | subtract with carry (discard block) |
| `ranlux48`              | subtract with carry (discard block) |
| `knuth_b`               | `minstd_rand0` with shuffle         |
| `philox4x32` (C++26)    | counter-based Philox                |
| `philox4x64` (C++26)    | counter-based Philox                |

[source](https://eel.is/c++draft/rand.predef)

## Thread Safety

Thread safety of `rand()` is not guaranteed and it
[may cause a data race](https://eel.is/c++draft/rand#c.math.rand-3.sentence-2). C++ random engines don't maintain a
hidden global state, meaning separate engine instances can be safely used across different threads without data races
([thread safety](https://eel.is/c++draft/res.on.data.races#3)). Generating a number modifies an engine's state, so
sharing a single engine between threads still requires synchronization.

## See Also

- [RandomNumberEngine](https://en.cppreference.com/w/cpp/named_req/RandomNumberEngine)
- [UniformRandomBitGenerator](https://en.cppreference.com/w/cpp/named_req/UniformRandomBitGenerator)
- [RandomNumberDistribution](https://en.cppreference.com/w/cpp/named_req/RandomNumberDistribution)
- [ChaCha20](https://cr.yp.to/chacha.html)
- [A PRNG Shootout](https://prng.di.unimi.it/)
- [PCG Random](https://pcg-random.org/)
- [Myths about /dev/urandom](https://www.2uo.de/myths-about-urandom/)
- [Boost.Random](https://www.boost.org/library/latest/random/)
