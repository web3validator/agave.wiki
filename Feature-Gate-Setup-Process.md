# Overview
This page seeks to explain why feature gates are used, how they work, and some of the mechanics for setting them up. Enablement is in a separate wiki page [here](Feature-Gate-Activation-Process).

# Why Feature Gates?
Feature gates are useful for ensuring the entire cluster is in sync when enabling some capability. Without feature gates, each validator would asynchronously enable the capability whenever they decide to update or pass some config parameter. This could tear the cluster apart if a feature results in different account state, hashing, ticks, etc. as updated vs. non-updated nodes will not be able to reach consensus. Any code update that changes whether a specific transaction will succeed or fail must be feature gated.

# How do Feature Gates Work?
Feature gates work by creating a keypair so that features can be identified by a pubkey (and activated via private key). The set of active/inactive features are stored in the Bank, and the set of active features gets updated on epoch boundaries (which is the exact same time with respect to slots across the cluster). Conditional logic can then be used in the code which queries whether a feature has been activated.

# How do I Add a Feature Gate?
Note: These instructions provide mechanics on June 2025. It is possible specific commands will have changed since then.
1. Create a new issue in the [Feature Gate Tracker repo](https://github.com/anza-xyz/feature-gate-tracker/issues). If you don't have access please contact the Anza devops team in [Solana Discord #devops](https://discord.com/channels/428295358100013066/560503042458517505). The Feature Gate Tracker Issue template contains further steps regarding how to generate keypair, create public module, and add desired feature switch logic
1. After code has been pushed in, refer to [Feature Activation Process](Feature-Gate-Activation-Process) for next steps