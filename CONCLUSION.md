Full inversion is theoretically impossible for non-injective hash functions because of the Pigeonhole Principle, not just practical difficulty.
Within a constrained domain, inversion becomes well-defined, but the avalanche effect makes the mapping structureless from the network's perspective.
No representation trick can fix this. The information-theoretic difficulty is in the function, not the encoding.
Experimentally confirmed: even memorization fails under realistic compute, because gradients from different examples cancel out and model capacity is insufficient to act as a lookup table.