Fixed raw API generation for constructors without a namespace that return a namespaced type (such as ``walletStakingInfo`` returning ``wallet.StakingInfo``), which made ``import hydrogram`` fail.
