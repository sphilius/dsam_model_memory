# CLAUDE.md - Project Context for AI Assistants

## Quick Reference

**Project**: DSAM (Dual-Space Agentic Memory)
**Purpose**: Advanced geometric memory system for AI agents combining Euclidean and Hyperbolic spaces
**Status**: Active development, functional prototype with web interface
**Tech Stack**: Python, PyTorch, sentence-transformers, ChromaDB, Flask, vis.js
**Lines of Code**: ~7,911 Python LOC
**License**: MIT

## What This Project Is

DSAM is a research project implementing a **content-addressable memory system** that operates on dual geometric manifolds. Unlike traditional memory systems requiring explicit IDs or addresses, DSAM retrieves memories purely through semantic similarity of content.

### Core Innovation

The system simultaneously represents memories in two geometric spaces:
- **Euclidean Space (768-dim)**: Captures concrete, lexical similarity using sentence-transformers/all-mpnet-base-v2
- **Hyperbolic Space (64-dim)**: Models hierarchical/abstract relationships using Poincaré ball geometry

This dual-space approach enables:
1. **Query-adaptive retrieval**: Concrete queries favor Euclidean matching, abstract queries favor Hyperbolic
2. **Bounded residual adaptation**: Memories evolve based on usage patterns without catastrophic drift
3. **Content-based addressing**: No memory IDs needed - content IS the address
4. **Rich provenance tracking**: Full version history, co-retrieval patterns, access counts

### The 5W1H Framework

Every memory is structured as a complete context:
- **Who**: Entity/actor involved
- **What**: Action, observation, or content
- **When**: Temporal information (ISO timestamps)
- **Where**: Location or context
- **Why**: Purpose, reasoning, or intent
- **How**: Method, approach, or process

## Project Architecture

### Directory Structure

```
/home/user/dsam_model_memory/
├── agent/                           # High-level memory agent API
│   └── memory_agent.py             # Main interface for memory operations
├── memory/                          # Core memory system
│   ├── dual_space_encoder.py      # Dual-space encoding (E + H)
│   ├── memory_store.py            # Main storage & retrieval logic
│   ├── chromadb_store.py          # ChromaDB backend
│   ├── adaptive_embeddings.py     # Residual adaptation system
│   ├── dynamic_clustering.py      # HDBSCAN clustering
│   ├── hopfield.py                # Hopfield network implementation
│   ├── block_manager.py           # Memory block management
│   └── temporal_query.py          # Temporal queries
├── embedding/                       # Embedding generation
│   ├── embedder.py                # Main embedder
│   └── singleton_embedder.py      # Singleton pattern for model sharing
├── llm/                            # LLM integration
│   ├── llm_interface.py           # LLM client
│   └── salience_model.py          # Salience computation
├── models/                         # Data models
│   ├── event.py                   # Event and 5W1H structures
│   └── memory_block.py            # Memory block model
├── static/                         # Web interface
│   ├── css/synthwave-theme.css    # Synthwave UI theme
│   ├── js/app.js                  # Frontend application
│   └── js/memory-pagination.js    # Pagination controls
├── templates/
│   └── index.html                 # Web interface template
├── tests/                          # Test suite (9 test files)
├── config.py                       # Central configuration
├── cli.py                          # Command-line interface
├── web_app.py                      # Flask web application
├── run_web.py                      # Web server launcher
├── simulate_conversations.py       # Conversation generator
├── run_benchmark.py                # Benchmarking tool
├── generate_benchmark_dataset.py   # Dataset generation
├── llama_server_client.py          # llama.cpp integration
├── clear_memories.py               # Memory cleanup utility
├── README.md                       # Main documentation
└── CONCEPTS.md                     # Mathematical foundations
```

### Key Files to Understand

1. **memory/dual_space_encoder.py** (Critical)
   - Implements dual-space encoding with numerical stability
   - Field-aware gating mechanism
   - Hyperbolic operations (exp/log maps, Möbius addition)
   - Query-adaptive space weighting (λ_E, λ_H)

2. **memory/memory_store.py** (Critical)
   - Content-addressable retrieval logic
   - Residual adaptation with momentum and bounds
   - HDBSCAN clustering integration
   - Provenance tracking

3. **agent/memory_agent.py** (Entry Point)
   - High-level API for remember/recall operations
   - Abstracts complexity from users

4. **web_app.py** (User Interface)
   - Flask REST API endpoints
   - Chat interface with space weight visualization
   - Memory management UI
   - Graph visualization with vis.js

5. **config.py** (Configuration)
   - All system parameters
   - Residual bounds, learning rates, HDBSCAN settings
   - Field-specific adaptation limits

## What's Been Accomplished

### Major Milestones

1. **Dual-Space Architecture Implementation** (commit 5f93e36)
   - Successfully rebuilt entire memory system for dual-space encoding
   - This was the most significant architectural change

2. **Content-Addressable Memory**
   - Fully functional semantic retrieval without explicit addresses
   - Multi-field queries working across all 5W1H dimensions

3. **Adaptive Learning System**
   - Bounded residual adaptation prevents drift
   - Scale-aware bounds (relative to anchor norms)
   - Field-level adaptation limits working correctly
   - Momentum-based updates smooth learning

4. **Web Interface** (multiple commits)
   - Interactive chat with real-time space weight display
   - Memory graph visualization with configurable HDBSCAN
   - Analytics dashboard tracking residual evolution
   - Synthwave-themed UI for aesthetic appeal

5. **Numerical Stability**
   - Hyperbolic operations hardened with norm clipping
   - Safe exp/log maps with epsilon stabilization
   - No boundary issues in Poincaré ball

6. **Testing Infrastructure**
   - 9 test files covering core functionality
   - test_dual_space.py validates dual-space encoding
   - test_api.py validates web endpoints
   - test_chromadb_directly.py validates storage

7. **Benchmarking System**
   - Automated benchmark generation
   - Performance measurement tools
   - Sample dataset in benchmark_datasets/

8. **Documentation**
   - Comprehensive README.md
   - CONCEPTS.md with full mathematical foundations
   - Visual examples (screenshots in root)

### Recent Work (Last 20 Commits)

- Fixed frontend issues and graph rendering (commits 3b93e0e, 078975a, ae1db3c)
- Updated examples with screenshots
- Enhanced styling with synthwave theme (b0c3772, b9e9d66, 51cbc28)
- Hardened application (5d9b1a5)
- Added mathematical documentation (4f670d4)
- Implemented conversation simulation (a16c04d)
- Dynamic memory blocks feature merged (PR #1)

## What's Worked Well

### Technical Successes

1. **Dual-Space Encoding**
   - Product distance metric (d_E^λ_E × d_H^λ_H) works excellently
   - Query-adaptive weighting successfully distinguishes concrete vs abstract queries
   - No issues with space incompatibility

2. **Hyperbolic Geometry**
   - Poincaré ball implementation is numerically stable
   - Hierarchical relationships captured effectively
   - No catastrophic failures near boundary (max_norm=0.999)

3. **Bounded Residuals**
   - Successfully prevents embedding drift
   - Memories adapt to usage without losing semantic coherence
   - Momentum smoothing (0.9) eliminates oscillations

4. **ChromaDB Integration**
   - Persistent storage works reliably
   - Efficient similarity search (<30ms for 1000 memories)
   - Full metadata preservation including provenance

5. **Web Interface**
   - vis.js graph visualization performs well up to 200 nodes
   - Real-time updates sub-second for <1000 memories
   - HDBSCAN parameter tuning via UI is intuitive

6. **HDBSCAN Clustering**
   - Automatically discovers meaningful clusters
   - No arbitrary capacity limits needed
   - Varying density clusters handled well

### Design Decisions That Paid Off

1. **Using all-mpnet-base-v2**: Superior semantic understanding worth the 768-dim size
2. **Relative bounds vs fixed**: Scale-aware bounds adapt better to different content types
3. **Product metric vs sum**: Handles different distance scales more naturally
4. **Field-aware gating**: Allows different fields to contribute differently to each space
5. **Immutable anchors**: Prevents catastrophic forgetting while allowing adaptation
6. **No memory capacity limits**: Dynamic clustering eliminates artificial constraints

## What Hasn't Worked / Known Issues

### Current Limitations

1. **Graph Visualization Performance**
   - Slows down significantly beyond 200 nodes
   - Need optimization for larger memory sets
   - Possible solution: Implement progressive rendering or sampling

2. **LLM Integration**
   - llama.cpp integration exists but not thoroughly tested
   - LLM-based salience computation not fully utilized
   - Server availability requirements not well documented

3. **Testing Coverage**
   - Tests exist but coverage incomplete
   - No integration tests for full end-to-end workflows
   - Benchmarking needs more diverse datasets

4. **Hyperbolic Projection Quality**
   - 64-dim hyperbolic space may be undersized for complex hierarchies
   - Learned projection (W_H) training not explicitly documented
   - Could benefit from better initialization strategies

5. **Field Adaptation Limits**
   - Hard-coded limits in config.py
   - No automatic tuning based on field characteristics
   - May not be optimal for all use cases

6. **Memory Management**
   - No automatic cleanup of old/irrelevant memories
   - Forgetting mechanism exists but not well integrated
   - No garbage collection strategy documented

7. **Documentation Gaps**
   - No quickstart guide for developers
   - API documentation incomplete
   - Mathematical concepts may be overwhelming for newcomers

### Issues from Git History

- Frontend had several rendering bugs (fixed in recent commits)
- ChromaDB locking issues when clearing memories (workaround: stop server first)
- Example images take up significant repo space (1MB+ each)

## What's Next / Future Work

### High Priority

1. **Optimize Graph Visualization**
   - Implement progressive loading for large graphs
   - Add sampling/filtering options
   - Consider WebGL for rendering

2. **Improve Testing**
   - Add integration tests for complete workflows
   - Increase test coverage to >80%
   - Add performance regression tests

3. **Memory Management**
   - Implement automatic cleanup strategies
   - Better forgetting mechanism integration
   - Add memory budget controls

4. **Documentation**
   - Create quickstart tutorial
   - Add API reference documentation
   - Simplify CONCEPTS.md for non-mathematicians

### Medium Priority

5. **Hyperbolic Space Optimization**
   - Experiment with larger hyperbolic dimensions (128, 256)
   - Better initialization for W_H projection matrix
   - Visualize hyperbolic embeddings directly

6. **LLM Integration**
   - Thoroughly test llama.cpp integration
   - Add support for other LLM backends (OpenAI, Anthropic)
   - Implement LLM-driven memory synthesis

7. **Benchmarking**
   - Create diverse benchmark datasets
   - Compare against baseline memory systems
   - Publish performance characteristics

8. **Field Adaptation**
   - Automatic tuning of field-specific limits
   - Per-memory-type adaptation strategies
   - Learning field importance from usage patterns

### Low Priority / Research Ideas

9. **Multi-Modal Memories**
   - Support for images, audio in memories
   - CLIP-style embeddings for visual content
   - Cross-modal retrieval

10. **Distributed Memory**
    - Multi-agent memory sharing
    - Federated learning for residuals
    - Privacy-preserving retrieval

11. **Temporal Reasoning**
    - Better temporal query support (already has temporal_query.py)
    - Time-aware decay of residuals
    - Historical context reconstruction

12. **Causal Memory**
    - Explicit causal relationships between memories
    - Counterfactual reasoning
    - What-if scenario exploration

## Development Workflow

### Getting Started

```bash
# Install dependencies
pip install -r requirements.txt

# Initialize memory system
python cli.py init

# Run tests
python tests/test_dual_space.py
python tests/test_model.py

# Launch web interface
python run_web.py  # http://localhost:5000

# Generate test data
python simulate_conversations.py
```

### Common Operations

```bash
# Store memory (CLI)
python cli.py remember --who "Alice" --what "implemented feature X" --how "using approach Y"

# Recall memories (CLI)
python cli.py recall --what "feature" --k 10

# View statistics
python cli.py stats

# Clear all memories (WARNING: destructive)
python clear_memories.py
```

### Configuration

Key settings in `config.py`:
- `DualSpaceConfig.euclidean_bound`: Max Euclidean residual (default 0.35)
- `DualSpaceConfig.hyperbolic_bound`: Max Hyperbolic residual (default 0.75)
- `DualSpaceConfig.learning_rate`: Residual update rate (default 0.01)
- `DualSpaceConfig.momentum`: Momentum for updates (default 0.9)
- `DualSpaceConfig.hdbscan_min_cluster_size`: Min cluster size (default 5)

### Testing Strategy

1. **Unit Tests**: Test individual components in isolation
2. **Integration Tests**: Test component interactions (NEEDED)
3. **Benchmark Tests**: Performance and scalability tests
4. **Visual Tests**: Manual verification via web interface

### Known Gotchas

1. **HuggingFace Rate Limiting**
   - Set `HF_HUB_OFFLINE=1` and `TRANSFORMERS_OFFLINE=1`
   - Pre-download all-mpnet-base-v2 model

2. **ChromaDB Locking**
   - Stop web server before running clear_memories.py
   - Only one process can access ChromaDB at a time

3. **High Residuals**
   - System auto-decays (factor 0.995)
   - Monitor via analytics dashboard
   - If persistent >bounds, may indicate issue

4. **Graph Rendering**
   - Performance degrades >200 nodes
   - Use filtering to reduce visible nodes
   - Consider increasing min_cluster_size

## Mathematical Foundations

See `CONCEPTS.md` for full details. Key concepts:

1. **Euclidean Distance**: Standard L2 norm for lexical similarity
2. **Hyperbolic Distance**: arcosh-based metric in Poincaré ball for hierarchies
3. **Product Metric**: D(q,m) = d_E^λ_E × d_H^λ_H for weighted combination
4. **Exponential Map**: Projects tangent space to Poincaré ball with tanh normalization
5. **Möbius Addition**: Hyperbolic vector addition maintaining curvature
6. **Bounded Residuals**: ||r|| ≤ B ensures stable adaptation without drift

## Performance Characteristics

- **Retrieval Latency**: <30ms for top-k with 1000 memories
- **Memory per Event**: ~7KB (embeddings + metadata + residuals)
- **Graph Rendering**: Optimized for ≤200 nodes
- **Real-time Updates**: Sub-second for <1000 memories
- **HDBSCAN**: Best with 20+ memories
- **Hyperbolic Stability**: No failures with max_norm=0.999

## Dependencies

Critical:
- `sentence-transformers>=2.2.0` - Embedding generation
- `torch>=2.0.0` - Neural network operations
- `chromadb>=0.4.0` - Vector storage
- `hdbscan>=0.8.0` - Clustering
- `flask>=2.3.0` - Web interface

Optional:
- llama.cpp server for LLM integration
- pytest for testing
- matplotlib/seaborn for visualization

## Project Philosophy

### Design Principles

1. **Content-addressable over ID-based**: Memories accessed by meaning, not location
2. **Geometric intelligence over heuristics**: Use mathematical structure, not rules
3. **Adaptive but stable**: Learn from usage without forgetting foundations
4. **No arbitrary limits**: Dynamic clustering instead of capacity constraints
5. **Provenance over blackbox**: Track full history of changes
6. **Visual understanding**: Make memory organization visible and explorable

### Research Goals

This project explores:
- Can dual geometric spaces improve memory retrieval for AI agents?
- How can memories adapt to usage patterns without catastrophic forgetting?
- What role does hyperbolic geometry play in hierarchical knowledge?
- Can content-addressable memory scale beyond simple key-value stores?

## Contributing Guidelines

When working on this project:

1. **Understand the math**: Read CONCEPTS.md before modifying core algorithms
2. **Maintain numerical stability**: Hyperbolic operations need careful handling
3. **Respect bounds**: Don't remove residual bounds without strong justification
4. **Test thoroughly**: Especially for dual-space encoding changes
5. **Document decisions**: Explain non-obvious design choices
6. **Preserve provenance**: Don't break version history tracking
7. **Visual feedback**: Update web interface to reflect backend changes

## Current Branch Status

- **Branch**: `claude/add-project-documentation-019qggtaveyKDHfCFYXmu38C`
- **Purpose**: Adding comprehensive project documentation
- **Status**: Clean working directory

## Troubleshooting Common Issues

**Issue**: "ChromaDB is locked"
**Solution**: Stop web server before running clear_memories.py

**Issue**: "Model not found" or HuggingFace errors
**Solution**: Set offline mode env vars and pre-download model

**Issue**: High residual norms
**Solution**: Check analytics dashboard, may need to increase decay_factor

**Issue**: Poor clustering
**Solution**: Adjust HDBSCAN parameters via web UI or config.py

**Issue**: Slow graph rendering
**Solution**: Reduce visible nodes or increase min_cluster_size

## Summary for Claude

When you encounter this project:

1. **It's a research prototype**, not production software - expect some rough edges
2. **The dual-space architecture is the core innovation** - don't simplify to single space
3. **Numerical stability is critical** - be careful with hyperbolic operations
4. **Content-addressable is the paradigm** - resist adding explicit memory IDs
5. **Bounded residuals prevent drift** - don't remove bounds without careful analysis
6. **Tests exist but coverage is incomplete** - verify changes manually via web interface
7. **The math is documented** - reference CONCEPTS.md when in doubt

This is a sophisticated system combining differential geometry, machine learning, and semantic memory. Approach changes thoughtfully and test thoroughly.

---

*Last updated: 2025-01-16*
*For questions or contributions, see README.md and CONCEPTS.md*
