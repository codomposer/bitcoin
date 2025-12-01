# Bitcoin Core Test Improvement Opportunities

This document lists opportunities to **add new test scripts** and **new test functions** to improve test coverage for Bitcoin Core. The focus is on additions rather than modifications to existing tests.

**Last Updated:** 2025-12-01
**Repository:** Bitcoin Core

---

## Table of Contents

1. [New Functional Test Scripts](#new-functional-test-scripts)
2. [New Test Functions for Existing Areas](#new-test-functions-for-existing-areas)
3. [New Unit Test Opportunities](#new-unit-test-opportunities)
4. [New Fuzz Test Targets](#new-fuzz-test-targets)
5. [Integration & System Test Opportunities](#integration--system-test-opportunities)
6. [Performance & Stress Test Opportunities](#performance--stress-test-opportunities)

---

## New Functional Test Scripts

### 1. Index-Related Tests

#### `feature_txindex_reorg.py` ⭐ High Priority
**Purpose:** Test transaction index behavior during chain reorganizations
- Test txindex consistency after deep reorgs
- Verify tx lookups work correctly after reorg
- Test txindex rebuild after corruption
- Test concurrent txindex queries during reorg
- Test txindex with assumeutxo

#### `feature_txindex_performance.py`
**Purpose:** Test txindex performance and edge cases
- Test txindex with large numbers of transactions
- Test txindex memory usage limits
- Test txindex sync from scratch on large chains
- Test txindex with transaction spam scenarios

#### `feature_blockfilterindex_comprehensive.py`
**Purpose:** Comprehensive block filter index testing
- Test all filter types (basic, extended if added)
- Test filter index consistency across reorgs
- Test filter index with pruning edge cases
- Test concurrent filter index queries
- Test filter index rebuild scenarios

### 2. Kernel Module Tests

#### `feature_kernel_validation.py` ⭐ High Priority
**Purpose:** Test kernel library validation capabilities
- Test kernel validation APIs
- Test kernel chainstate management
- Test kernel with different consensus parameters
- Test kernel error handling
- Test kernel library thread safety

#### `feature_kernel_reindex.py`
**Purpose:** Test kernel-specific reindexing scenarios
- Test kernel reindex with corruption
- Test kernel chainstate recovery
- Test kernel validation during reindex

### 3. Network Transport Tests

#### `p2p_v2_upgrade_scenarios.py`
**Purpose:** Test v1 to v2 transport upgrade paths
- Test network with mixed v1/v2 nodes
- Test upgrade rollback scenarios
- Test v2 transport negotiation failures
- Test v2 transport with firewalls/NAT

#### `p2p_tor_integration.py`
**Purpose:** Test Tor network integration (if Tor available)
- Test Tor connection establishment
- Test Tor hidden service functionality
- Test Tor address propagation
- Test Tor-only node operation
- Test clearnet + Tor mixed operation

#### `p2p_i2p_integration.py`
**Purpose:** Comprehensive I2P network integration
- Test I2P connection establishment and persistence
- Test I2P address propagation and validation
- Test I2P-only node operation
- Test mixed clearnet/Tor/I2P operation
- Test I2P session recovery after restart

#### `p2p_connection_slot_management.py`
**Purpose:** Test connection slot allocation and limits
- Test outbound connection slot limits
- Test inbound connection slot limits
- Test connection slot priority (anchor, manual, etc.)
- Test connection eviction with full slots
- Test block-relay-only connection slots

#### `p2p_dos_mitigation.py`
**Purpose:** Test DoS mitigation mechanisms
- Test resource exhaustion attack mitigations
- Test invalid message flooding protection
- Test CPU exhaustion attack protection
- Test memory exhaustion attack protection
- Test bandwidth exhaustion mitigations

### 4. Mining & Template Generation

#### `mining_template_edge_cases.py`
**Purpose:** Test block template generation edge cases
- Test template generation with full mempool
- Test template with conflicting transactions
- Test template with maximum sigops
- Test template with package transactions
- Test template with TRUC/ephemeral dust
- Test template size limits and optimization

#### `mining_cpfp_package_selection.py`
**Purpose:** Test CPFP package selection in mining
- Test ancestor/descendant package mining
- Test package feerate calculation
- Test package selection with multiple packages
- Test package selection with conflicting packages

#### `mining_cluster_mempool.py`
**Purpose:** Test cluster mempool mining strategies
- Test cluster linearization for mining
- Test cluster-based fee optimization
- Test cluster splits and merges
- Test mining with large clusters

### 5. Policy & Mempool Tests

#### `mempool_cluster_limits.py`
**Purpose:** Test cluster mempool size and topology limits
- Test cluster size limits
- Test cluster count limits
- Test cluster topology restrictions
- Test cluster splitting and merging

#### `mempool_rbf_edge_cases.py`
**Purpose:** Additional RBF edge case testing
- Test RBF with complex dependency chains
- Test RBF with package conflicts
- Test RBF with cluster mempool
- Test RBF incentive compatibility edge cases
- Test RBF with TRUC transactions

#### `mempool_eviction_strategies.py`
**Purpose:** Test mempool eviction algorithms
- Test descendant-based eviction
- Test cluster-based eviction
- Test eviction with pinning scenarios
- Test eviction performance with full mempool

#### `policy_standardness_edge_cases.py`
**Purpose:** Test transaction standardness rules edge cases
- Test all non-standard transaction types
- Test standardness with different script types
- Test standardness with SegWit/Taproot
- Test standardness policy changes

### 6. Wallet Tests

#### `wallet_coin_selection_advanced.py`
**Purpose:** Advanced coin selection algorithm testing
- Test coin selection with privacy considerations
- Test coin selection with mixed output types
- Test coin selection optimization algorithms
- Test coin selection with large UTxO sets
- Test coin selection with cluster mempool

#### `wallet_fee_estimation_edge_cases.py`
**Purpose:** Test wallet fee estimation edge cases
- Test fee estimation with volatile mempool
- Test fee estimation with cluster mempool
- Test fee estimation fallback mechanisms
- Test fee estimation with long confirmation delays

#### `wallet_descriptor_advanced.py`
**Purpose:** Advanced descriptor wallet functionality
- Test complex descriptor expressions
- Test descriptor with multiple derivation paths
- Test descriptor recovery scenarios
- Test descriptor performance with large wallets
- Test descriptor with hardware wallet integration

#### `wallet_musig_advanced.py`
**Purpose:** Comprehensive MuSig2 testing
- Test MuSig2 multi-party signing
- Test MuSig2 key aggregation
- Test MuSig2 nonce generation and commitment
- Test MuSig2 partial signature aggregation
- Test MuSig2 error handling

#### `wallet_silent_payments.py` (if/when implemented)
**Purpose:** Test silent payments functionality
- Test silent payment address generation
- Test silent payment scanning
- Test silent payment spending
- Test silent payment with descriptors

### 7. RPC Interface Tests

#### `rpc_batch_requests.py`
**Purpose:** Test RPC batch request handling
- Test large batch requests
- Test batch request error handling
- Test batch request with mixed success/failure
- Test batch request performance
- Test batch request size limits

#### `rpc_authentication_methods.py`
**Purpose:** Test various RPC authentication methods
- Test cookie authentication
- Test user/password authentication
- Test authentication failures
- Test authentication with multiple users
- Test authentication permissions

#### `rpc_error_handling.py`
**Purpose:** Comprehensive RPC error handling
- Test error responses for all RPC methods
- Test malformed RPC requests
- Test RPC with invalid parameters
- Test RPC timeout scenarios
- Test RPC during node shutdown

#### `rpc_versioning.py`
**Purpose:** Test RPC API versioning and compatibility
- Test deprecated RPC methods
- Test RPC backward compatibility
- Test RPC parameter evolution
- Test RPC response format stability

### 8. Configuration & Initialization

#### `feature_config_validation.py`
**Purpose:** Test configuration file validation
- Test invalid configuration values
- Test configuration conflicts
- Test configuration override precedence
- Test configuration with environment variables
- Test configuration file include chains

#### `feature_datadir_management.py`
**Purpose:** Test data directory management
- Test datadir creation and permissions
- Test datadir migration
- Test datadir corruption recovery
- Test datadir with symlinks
- Test datadir size limits

#### `feature_startup_performance.py`
**Purpose:** Test startup performance and optimization
- Test startup time with large chainstate
- Test startup with various indexes
- Test startup cache usage
- Test startup with assumeutxo
- Test parallel startup operations

### 9. Advanced Features

#### `feature_assumeutxo_advanced.py`
**Purpose:** Advanced assumeutxo testing
- Test assumeutxo with multiple snapshots
- Test assumeutxo snapshot validation
- Test assumeutxo background sync
- Test assumeutxo snapshot mismatch detection
- Test assumeutxo with pruning

#### `feature_blocksxor_advanced.py`
**Purpose:** Advanced blocks XOR testing
- Test blocksxor with corruption detection
- Test blocksxor performance
- Test blocksxor with pruning
- Test blocksxor undo/redo operations

#### `feature_asmap_updates.py`
**Purpose:** Test ASMAP update mechanisms
- Test ASMAP loading and validation
- Test ASMAP hot-reload
- Test ASMAP with invalid data
- Test ASMAP impact on peer selection
- Test ASMAP with Tor/I2P

### 10. External Interfaces

#### `interface_zmq_comprehensive.py`
**Purpose:** Comprehensive ZMQ testing
- Test all ZMQ notification types
- Test ZMQ with high message volume
- Test ZMQ connection handling
- Test ZMQ with multiple subscribers
- Test ZMQ error handling and recovery

#### `interface_rest_comprehensive.py`
**Purpose:** Comprehensive REST API testing
- Test all REST endpoints
- Test REST with various content types
- Test REST error responses
- Test REST rate limiting
- Test REST with large responses

#### `interface_usdt_comprehensive.py`
**Purpose:** Comprehensive USDT tracing tests
- Test all USDT tracepoints
- Test USDT performance impact
- Test USDT with high-frequency events
- Test USDT data accuracy

---

## New Test Functions for Existing Areas

### Feature Tests

#### `feature_rbf.py` - Add test functions:
- `test_rbf_with_cluster_mempool()` - Test RBF behavior with cluster mempool
- `test_rbf_incentive_compatibility_edge_cases()` - Test edge cases of incentive compatibility
- `test_rbf_with_large_packages()` - Test RBF with large transaction packages

#### `feature_taproot.py` - Add test functions:
- `test_taproot_annex_validation()` - Test annex field validation
- `test_taproot_control_block_edge_cases()` - Test control block size and structure edge cases
- `test_taproot_deep_script_trees()` - Test very deep Taproot script trees
- `test_taproot_key_spend_edge_cases()` - Test key-path spending edge cases

#### `feature_segwit.py` - Add test functions:
- `test_segwit_nested_edge_cases()` - Test nested SegWit edge cases
- `test_segwit_witness_malleability()` - Test witness malleability scenarios
- `test_segwit_weight_calculation_edge_cases()` - Test transaction weight edge cases

### P2P Tests

#### `p2p_tx_download.py` - Add test functions:
- `test_tx_download_with_package_relay()` - Test package transaction download
- `test_tx_download_prioritization()` - Test transaction download prioritization
- `test_tx_download_orphan_resolution()` - Test orphan transaction resolution strategies

#### `p2p_headers_sync.py` - Add test functions:
- `test_headers_sync_with_assumeutxo()` - Test header sync with assumeutxo
- `test_headers_sync_checkpoint_validation()` - Test checkpoint validation during sync
- `test_headers_presync_edge_cases()` - Test headers presync edge cases

### Mempool Tests

#### `mempool_accept.py` - Add test functions:
- `test_accept_with_cluster_limits()` - Test acceptance with cluster size limits
- `test_accept_with_dynamic_mempool_size()` - Test acceptance with changing mempool size
- `test_accept_rate_limiting()` - Test transaction acceptance rate limiting

#### `mempool_packages.py` - Add test functions:
- `test_package_cluster_formation()` - Test how packages form clusters
- `test_package_with_conflicts()` - Test package handling with conflicts
- `test_package_eviction()` - Test package eviction scenarios

### Wallet Tests

#### `wallet_basic.py` - Add test functions:
- `test_wallet_with_cluster_mempool()` - Test wallet operations with cluster mempool
- `test_wallet_concurrent_operations()` - Test concurrent wallet operations
- `test_wallet_large_transaction_history()` - Test wallet with large transaction history

#### `wallet_taproot.py` - Add test functions:
- `test_taproot_descriptor_backup_restore()` - Test backup/restore of Taproot descriptors
- `test_taproot_batch_signing()` - Test batch signing of Taproot transactions
- `test_taproot_musig_integration()` - Test MuSig integration with Taproot

### RPC Tests

#### `rpc_blockchain.py` - Add test functions:
- `test_getchaintxstats_edge_cases()` - Test getchaintxstats with various block ranges
- `test_getblockstats_performance()` - Test getblockstats with large blocks
- `test_scantxoutset_with_descriptors()` - Test scantxoutset with complex descriptors

#### `rpc_psbt.py` - Add test functions:
- `test_psbt_with_taproot()` - Test PSBT with Taproot inputs/outputs
- `test_psbt_combiner_edge_cases()` - Test PSBT combining edge cases
- `test_psbt_finalization_edge_cases()` - Test PSBT finalization edge cases

### Mining Tests

#### `mining_basic.py` - Add test functions:
- `test_mining_with_cluster_mempool()` - Test mining template with cluster mempool
- `test_mining_package_selection()` - Test package selection for mining
- `test_mining_template_update_performance()` - Test template update performance

---

## New Unit Test Opportunities

### 1. Core Validation Unit Tests

#### `src/test/cluster_mempool_tests.cpp` ⭐ High Priority
**Purpose:** Unit tests for cluster mempool implementation
- Test cluster linearization algorithm
- Test cluster size calculations
- Test cluster splitting and merging logic
- Test cluster limit enforcement
- Test cluster feerate calculations

#### `src/test/package_validation_tests.cpp`
**Purpose:** Unit tests for package validation
- Test package validation rules
- Test package topology validation
- Test package feerate calculation
- Test package conflict detection

#### `src/test/ephemeral_policy_tests.cpp`
**Purpose:** Unit tests for ephemeral dust policy
- Test ephemeral dust detection
- Test ephemeral dust spending rules
- Test ephemeral dust with TRUC transactions

### 2. Index Unit Tests

#### `src/test/txindex_tests.cpp`
**Purpose:** Transaction index unit tests
- Test txindex database operations
- Test txindex lookup performance
- Test txindex with pruning
- Test txindex corruption recovery

#### `src/test/blockfilterindex_tests.cpp`
**Purpose:** Block filter index unit tests
- Test filter generation for all block types
- Test filter serialization/deserialization
- Test filter matching algorithm
- Test filter index database operations

### 3. Network Unit Tests

#### `src/test/v2_transport_tests.cpp`
**Purpose:** v2 transport protocol unit tests
- Test v2 transport encryption/decryption
- Test v2 transport handshake
- Test v2 transport message framing
- Test v2 transport error handling

#### `src/test/connection_management_tests.cpp`
**Purpose:** Connection management unit tests
- Test connection slot allocation
- Test connection eviction algorithm
- Test connection type prioritization
- Test connection limit enforcement

### 4. Policy Unit Tests

#### `src/test/truc_policy_tests.cpp`
**Purpose:** TRUC policy unit tests
- Test TRUC transaction validation
- Test TRUC topology rules
- Test TRUC with RBF
- Test TRUC edge cases

#### `src/test/package_rbf_tests.cpp`
**Purpose:** Package RBF unit tests
- Test package RBF validation
- Test package RBF incentive compatibility
- Test package RBF with clusters

### 5. Wallet Unit Tests

#### `src/wallet/test/coin_selection_advanced_tests.cpp`
**Purpose:** Advanced coin selection tests
- Test branch and bound algorithm edge cases
- Test knapsack solver edge cases
- Test SRD algorithm
- Test coin selection with large UTxO sets
- Test coin selection performance

#### `src/wallet/test/descriptor_advanced_tests.cpp`
**Purpose:** Advanced descriptor tests
- Test all descriptor types
- Test descriptor derivation
- Test descriptor checksum validation
- Test descriptor parsing edge cases

### 6. Kernel Unit Tests

#### `src/test/kernel/chainstate_tests.cpp`
**Purpose:** Kernel chainstate tests
- Test kernel chainstate initialization
- Test kernel validation APIs
- Test kernel error handling
- Test kernel thread safety

#### `src/test/kernel/validation_tests.cpp`
**Purpose:** Kernel validation tests
- Test kernel block validation
- Test kernel transaction validation
- Test kernel consensus checks

### 7. Utility Unit Tests

#### `src/test/assumeutxo_tests.cpp`
**Purpose:** AssumeUTXO utility tests
- Test snapshot loading
- Test snapshot validation
- Test snapshot hash calculation
- Test background sync coordination

#### `src/test/asmap_tests.cpp`
**Purpose:** ASMAP unit tests
- Test ASMAP parsing
- Test ASMAP lookup
- Test ASMAP validation
- Test ASMAP with edge cases

---

## New Fuzz Test Targets

### 1. High-Value Fuzz Targets

#### `src/test/fuzz/cluster_linearization.cpp` ⭐ High Priority
**Purpose:** Fuzz cluster linearization algorithm
- Fuzz cluster topology generation
- Fuzz linearization algorithm
- Find edge cases in cluster calculations

#### `src/test/fuzz/package_validation.cpp` ⭐ High Priority
**Purpose:** Fuzz package validation
- Fuzz package structures
- Fuzz package validation rules
- Find edge cases in package handling

#### `src/test/fuzz/v2_transport.cpp`
**Purpose:** Fuzz v2 transport protocol
- Fuzz v2 handshake
- Fuzz v2 message decryption
- Fuzz v2 error handling

#### `src/test/fuzz/descriptor_advanced.cpp`
**Purpose:** Fuzz advanced descriptor features
- Fuzz complex descriptor expressions
- Fuzz descriptor derivation
- Fuzz descriptor parsing

#### `src/test/fuzz/taproot_validation.cpp`
**Purpose:** Fuzz Taproot validation
- Fuzz Taproot script tree validation
- Fuzz Taproot witness validation
- Fuzz Taproot signature validation

### 2. Additional Fuzz Targets

#### `src/test/fuzz/truc_policy.cpp`
**Purpose:** Fuzz TRUC transaction policy
- Fuzz TRUC validation
- Fuzz TRUC topology checks
- Fuzz TRUC with RBF

#### `src/test/fuzz/ephemeral_dust.cpp`
**Purpose:** Fuzz ephemeral dust handling
- Fuzz ephemeral dust detection
- Fuzz ephemeral dust spending

#### `src/test/fuzz/asmap.cpp`
**Purpose:** Fuzz ASMAP handling
- Fuzz ASMAP parsing
- Fuzz ASMAP lookups
- Fuzz invalid ASMAP data

#### `src/test/fuzz/assumeutxo.cpp`
**Purpose:** Fuzz assumeutxo snapshot handling
- Fuzz snapshot loading
- Fuzz snapshot validation
- Fuzz snapshot data

---

## Integration & System Test Opportunities

### 1. Multi-Node Integration Tests

#### Test: **Cross-Version Compatibility Suite**
**Location:** `test/functional/compatibility_*.py`
- Test network with mixed Bitcoin Core versions
- Test wallet compatibility across versions
- Test P2P protocol compatibility
- Test RPC compatibility

#### Test: **Large Network Simulation**
**Location:** `test/functional/network_simulation.py`
- Test network with 50+ nodes
- Test network partitions and merges
- Test eclipse attack resistance
- Test Sybil attack resistance

### 2. Performance Benchmarks

#### Test: **Mempool Performance Benchmarks**
**Location:** `src/bench/mempool_advanced.cpp`
- Benchmark cluster mempool operations
- Benchmark package validation
- Benchmark eviction performance
- Benchmark RBF validation

#### Test: **Validation Performance Benchmarks**
**Location:** `src/bench/validation_advanced.cpp`
- Benchmark block validation with various block types
- Benchmark UTXO cache performance
- Benchmark signature validation performance

### 3. Stress Tests

#### Test: **Mempool Stress Test**
**Location:** `test/functional/mempool_stress_advanced.py`
- Stress test mempool with transaction flooding
- Stress test cluster formation and eviction
- Stress test RBF with high transaction volume
- Test memory limits under stress

#### Test: **P2P Stress Test**
**Location:** `test/functional/p2p_stress.py`
- Stress test with rapid peer connections/disconnections
- Stress test with high message volume
- Stress test with large blocks/transactions
- Test bandwidth limits under stress

---

## Performance & Stress Test Opportunities

### 1. Blockchain Performance Tests

#### `bench/validation_taproot.cpp`
**Purpose:** Benchmark Taproot validation performance
- Benchmark Taproot script validation
- Benchmark Taproot signature validation
- Benchmark Taproot with different script tree depths

#### `bench/assumeutxo_loading.cpp`
**Purpose:** Benchmark assumeutxo snapshot loading
- Benchmark snapshot loading time
- Benchmark snapshot validation time
- Benchmark background sync performance

### 2. Network Performance Tests

#### `bench/p2p_message_processing.cpp`
**Purpose:** Benchmark P2P message processing
- Benchmark message deserialization
- Benchmark message validation
- Benchmark message routing

#### `bench/v2_transport.cpp`
**Purpose:** Benchmark v2 transport performance
- Benchmark v2 encryption/decryption
- Benchmark v2 handshake
- Compare v1 vs v2 performance

### 3. Wallet Performance Tests

#### `bench/wallet_coin_selection_large.cpp`
**Purpose:** Benchmark coin selection with large UTxO sets
- Benchmark coin selection algorithms with 10k+ UTxOs
- Benchmark coin selection with various target amounts
- Compare different coin selection strategies

#### `bench/wallet_descriptor_operations.cpp`
**Purpose:** Benchmark descriptor wallet operations
- Benchmark descriptor parsing
- Benchmark descriptor derivation
- Benchmark descriptor signing

---

## Priority Recommendations

### ⭐ **Highest Priority** (Should be implemented first)

1. `feature_kernel_validation.py` - Core functionality with light coverage
2. `cluster_linearization.cpp` (fuzz) - Critical algorithm for cluster mempool
3. `package_validation.cpp` (fuzz) - Critical for package relay
4. `feature_txindex_reorg.py` - Important for index reliability
5. `src/test/cluster_mempool_tests.cpp` - Core functionality for future mempool

### 🔶 **High Priority** (Important additions)

1. `p2p_v2_upgrade_scenarios.py` - Important for network upgrade
2. `mining_cluster_mempool.py` - Important for mining with new mempool
3. `wallet_coin_selection_advanced.py` - Critical for wallet efficiency
4. `rpc_batch_requests.py` - Common use case, needs coverage
5. `mempool_cluster_limits.py` - Important for DoS protection

### 🔷 **Medium Priority** (Valuable but less critical)

1. I2P/Tor integration tests
2. Advanced descriptor tests
3. Performance benchmarks
4. Stress tests
5. Additional fuzz targets

---

## Implementation Guidelines

### For New Test Scripts

1. **Follow existing patterns:** Use the test framework in `test/functional/test_framework/`
2. **Use descriptive names:** Follow the naming convention `<category>_<feature>_<aspect>.py`
3. **Add documentation:** Include docstrings explaining what the test covers
4. **Make tests atomic:** Each test should focus on one specific feature or scenario
5. **Add to test_runner.py:** Add new tests to BASE_SCRIPTS or EXTENDED_SCRIPTS

### For New Test Functions

1. **Keep focused:** Each function should test one specific behavior
2. **Use clear names:** Function names should describe what is being tested
3. **Add comments:** Explain complex test scenarios
4. **Assert thoroughly:** Check all expected behavior, not just happy path
5. **Test edge cases:** Focus on boundary conditions and error cases

### For New Unit Tests

1. **Use Boost Test framework:** Follow existing patterns in `src/test/`
2. **Test in isolation:** Unit tests should not depend on external state
3. **Cover edge cases:** Focus on boundary conditions and error paths
4. **Performance:** Keep unit tests fast (< 100ms per test)

### For New Fuzz Tests

1. **Target complex logic:** Focus on parsing, validation, and complex algorithms
2. **Maximize coverage:** Structure input to explore different code paths
3. **Check invariants:** Use assertions to verify invariants hold
4. **Merge corpus:** Contribute valuable corpus entries

---

## Notes

- This document focuses on **additions** (new tests) rather than modifications
- Priority levels are suggestions based on code criticality and current coverage gaps
- Some tests may require enabling optional features (Tor, I2P, etc.)
- Consider implementing tests incrementally, starting with highest priority items
- Update this document as new features are added to Bitcoin Core

---

## Contributing

When implementing tests from this list:

1. Check if the test already exists or is in development
2. Follow Bitcoin Core's contributing guidelines
3. Ensure tests pass reliably in CI
4. Add appropriate documentation
5. Consider reviewing related tests for patterns and best practices

---

**Document Status:** Living document - should be updated as Bitcoin Core evolves
