# CoreMatch: A General-Purpose Matching Engine

## Technical Specification v2.0

---

## Executive Summary

CoreMatch is a general-purpose constraint resolution engine designed for data-intensive matching applications. It decomposes the matching problem into four orthogonal primitives: **Loader**, **Transformer**, **Policy**, and **Score**. This architecture supports explainability by design, scales to millions of candidates through staged retrieval, and maintains portability across TypeScript and Python runtimes.

The system follows Postel's Law extended to data systems: liberal in inputs (adapters, sources), strict in outputs (typed recommendations with full attribution). The hexagonal architecture enables rapid capability evolution while providing versioned stability guarantees to clients.

---

## Table of Contents

1. [Core Primitives](#1-core-primitives)
2. [Type System](#2-type-system)
3. [Data Architecture](#3-data-architecture)
4. [Retrieval Pipeline](#4-retrieval-pipeline)
5. [Policy Engine](#5-policy-engine)
6. [Scoring System](#6-scoring-system)
7. [Neural Network Layer](#7-neural-network-layer)
8. [Persistence Layer](#8-persistence-layer)
9. [Caching Strategy](#9-caching-strategy)
10. [Multi-Tenancy](#10-multi-tenancy)
11. [Vault Integration](#11-vault-integration)
12. [Therify Domain Implementation](#12-therify-domain-implementation)
13. [Implementation Roadmap](#13-implementation-roadmap)

---

## 1. Core Primitives

### 1.1 Conceptual Model

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CoreMatch Engine                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Need<T>                                           Recommendations<R[]>    │
│      │                                                       ▲              │
│      │                                                       │              │
│      ▼                                                       │              │
│   ┌─────────────────────────────────────────────────────────────┐          │
│   │                        CoreMatch                            │          │
│   │                                                             │          │
│   │   ┌─────────────────────────────────────────────────────┐  │          │
│   │   │  Loader<T, X extends Transformer<T>> = Resource<T>[]│  │          │
│   │   └─────────────────────────────────────────────────────┘  │          │
│   │                           │                                 │          │
│   │                           ▼                                 │          │
│   │   ┌─────────────────────────────────────────────────────┐  │          │
│   │   │           Transformer<T> = Resource<T>              │  │          │
│   │   └─────────────────────────────────────────────────────┘  │          │
│   │                           │                                 │          │
│   │                           ▼                                 │          │
│   │   ┌─────────────────────────────────────────────────────┐  │          │
│   │   │        Policy<Need, Resource> → boolean             │  │          │
│   │   └─────────────────────────────────────────────────────┘  │          │
│   │                           │                                 │          │
│   │                           ▼                                 │          │
│   │   ┌─────────────────────────────────────────────────────┐  │          │
│   │   │     Score<Need, Resource> → [number, Criteria]      │  │          │
│   │   └─────────────────────────────────────────────────────┘  │          │
│   │                                                             │          │
│   └─────────────────────────────────────────────────────────────┘          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Primitive Definitions

| Primitive | Signature | Responsibility |
|-----------|-----------|----------------|
| **Loader** | `<T, X extends Transformer<T>> → Resource<T>[]` | Sources candidates from storage; composable with transformers |
| **Transformer** | `<T> → Resource<T>` | Enriches, normalizes, or projects resources |
| **Policy** | `<Need, Resource> → boolean` | Hard constraints. Binary pass/fail. Dealbreakers. |
| **Score** | `<Need, Resource> → [number, Criteria]` | Soft ranking with mandatory attribution |

### 1.3 Design Principles

**Separation of Concerns:**
- Policies filter (must match)
- Scores rank (how well)
- These are distinct, not conflated through "dealbreakers as weighted features"

**Explainability by Construction:**
- `Score` returns `[number, Criteria]`, not just a number
- Every scorer must articulate why
- You cannot return a score without explaining it

**Composability:**
- Loaders compose with Transformers at the type level
- Policies compose via boolean logic
- Scores aggregate through configurable reduction

---

## 2. Type System

### 2.1 Core Types

```typescript
// The need being matched against
interface Need<T> {
  id: string;
  domain: T;
  attributes: Record<string, AttributeValue>;
  preferences?: PreferenceSet;
}

// A matchable resource
interface Resource<T> {
  id: string;
  domain: T;
  attributes: Record<string, AttributeValue>;
  metadata?: ResourceMetadata;
}

// Attribute value types
type AttributeValue = 
  | string 
  | number 
  | boolean 
  | string[] 
  | number[];

// Preference configuration
interface PreferenceSet {
  weights: Record<string, ImportanceLevel>;
  dealbreakers: string[];
}

type ImportanceLevel = 
  | 'not_important'      // 0.25x
  | 'somewhat_important' // 0.50x
  | 'important'          // 1.00x
  | 'very_important'     // 1.50x
  | 'essential';         // 2.00x
```

### 2.2 Primitive Types

```typescript
// Loader: sources candidates, optionally with inline transformation
type Loader<T, X extends Transformer<T> = Transformer<T>> = (
  need: Need<T>,
  config: LoaderConfig
) => Promise<Resource<T>[]>;

// Transformer: enriches or normalizes resources
type Transformer<T> = (
  resource: Resource<T>,
  context?: TransformContext
) => Resource<T>;

// Policy: binary constraint check
type Policy<N, R> = (
  need: N,
  resource: R
) => PolicyResult;

interface PolicyResult {
  pass: boolean;
  key: string;
  reason?: string;  // Human-readable explanation when fail
}

// Score: ranked evaluation with mandatory attribution
type Score<N, R> = (
  need: N,
  resource: R,
  weight: number
) => ScoreResult;

interface ScoreResult {
  value: number;           // 0-1 normalized
  weight: number;
  criteria: Criteria;
}

interface Criteria {
  key: string;
  matched: boolean;
  contribution: number;    // Actual contribution to final score
  explanation: ExplanationSet;
}

interface ExplanationSet {
  user: string;            // User-facing explanation
  navigator: string;       // Care navigator detail
  provider: string;        // Provider perspective (inverted)
  debug?: Record<string, unknown>;
}
```

### 2.3 Recommendation Output

```typescript
interface Recommendation<R> {
  resource: R;
  score: number;
  rank: number;
  
  // Full attribution
  breakdown: Criteria[];
  
  // Policy results (all passed, or wouldn't be here)
  policies: PolicyResult[];
  
  // Explanation at each audience level
  explanations: {
    user: string;
    navigator: NavigatorExplanation;
    provider: ProviderExplanation;
  };
}

interface NavigatorExplanation {
  strengths: Array<{ category: string; contribution: number; detail: string }>;
  gaps: Array<{ category: string; detail: string }>;
  comparison?: Array<{
    vsResourceId: string;
    advantages: string[];
    disadvantages: string[];
  }>;
}

interface ProviderExplanation {
  matchedCategories: string[];
  positioning: {
    description: string;
    topCommunities: string[];
    topConcerns: string[];
  };
}
```

---

## 3. Data Architecture

### 3.1 Storage Layer Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           STORAGE ARCHITECTURE                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                         PostgreSQL                                   │  │
│   │                                                                      │  │
│   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │  │
│   │   │   Resources  │  │   Policies   │  │   Weights    │             │  │
│   │   │   (indexed)  │  │  (compiled)  │  │  (versioned) │             │  │
│   │   └──────────────┘  └──────────────┘  └──────────────┘             │  │
│   │                                                                      │  │
│   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │  │
│   │   │  Outcomes    │  │  Embeddings  │  │   Audit      │             │  │
│   │   │  (learning)  │  │  (pgvector)  │  │   Trail      │             │  │
│   │   └──────────────┘  └──────────────┘  └──────────────┘             │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                            Redis                                     │  │
│   │                                                                      │  │
│   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │  │
│   │   │ Score Cache  │  │ Policy Cache │  │  Pub/Sub     │             │  │
│   │   │ (sorted set) │  │  (bloom)     │  │  (invalidate)│             │  │
│   │   └──────────────┘  └──────────────┘  └──────────────┘             │  │
│   │                                                                      │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Index Strategy

| Data Type | Index Type | Use Case |
|-----------|------------|----------|
| Set attributes (communities, concerns) | GIN on array | `WHERE communities && $1` |
| Exact match (ethnicity, gender) | B-tree | `WHERE ethnicity = $1` |
| Boolean flags (accepting_new_clients) | Partial index | Filter common case |
| Embeddings | HNSW (pgvector) | ANN retrieval |
| Composite filters | Composite B-tree | Multi-column WHERE |

```sql
-- Example index definitions
CREATE INDEX idx_resources_communities ON resources USING GIN (communities);
CREATE INDEX idx_resources_accepting ON resources (id) WHERE accepting_new_clients = true;
CREATE INDEX idx_resources_embedding ON resources USING hnsw (embedding vector_cosine_ops);
CREATE INDEX idx_resources_composite ON resources (state, insurance_accepted) 
  WHERE accepting_new_clients = true;
```

### 3.3 Materialized Views

Pre-compute common candidate sets:

```sql
-- Resources by state and insurance
CREATE MATERIALIZED VIEW resources_by_state_insurance AS
SELECT 
  r.*,
  s.state,
  i.insurance
FROM resources r
CROSS JOIN LATERAL unnest(r.states) AS s(state)
CROSS JOIN LATERAL unnest(r.insurance_accepted) AS i(insurance)
WHERE r.accepting_new_clients = true;

CREATE INDEX idx_mv_state_insurance ON resources_by_state_insurance (state, insurance);

-- Refresh schedule
-- REFRESH MATERIALIZED VIEW CONCURRENTLY resources_by_state_insurance;
```

---

## 4. Retrieval Pipeline

### 4.1 Staged Retrieval Funnel

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           RETRIEVAL FUNNEL                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   Full Corpus                                    ~50,000 resources          │
│        │                                                                    │
│        ▼                                                                    │
│   ┌─────────────────┐                                                       │
│   │ Policy Pushdown │  SQL WHERE clauses                                    │
│   │   (database)    │  Hard constraints executed in DB                      │
│   └────────┬────────┘                                                       │
│            │                                     ~2,000 candidates          │
│            ▼                                                                │
│   ┌─────────────────┐                                                       │
│   │  ANN Retrieval  │  pgvector <-> distance                                │
│   │   (database)    │  Embedding similarity                                 │
│   └────────┬────────┘                                                       │
│            │                                     ~100 candidates            │
│            ▼                                                                │
│   ┌─────────────────┐                                                       │
│   │ Precise Scoring │  Neural network forward pass                          │
│   │  (application)  │  Full attribution                                     │
│   └────────┬────────┘                                                       │
│            │                                     ~10 recommendations        │
│            ▼                                                                │
│   Ranked Results with Explanations                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Loader Implementation

```typescript
interface LoaderConfig {
  limit?: number;
  offset?: number;
  includeEmbeddings?: boolean;
  policyPushdown?: CompiledPolicy[];
}

// Database loader with policy pushdown
const createDatabaseLoader = <T>(
  db: DatabaseClient,
  tableName: string
): Loader<T> => async (need, config) => {
  const { policyPushdown = [], limit = 100 } = config;
  
  // Compile policies to SQL WHERE clauses
  const whereClause = compilePolicies(policyPushdown, need);
  
  // Execute query with pushdown
  const resources = await db.query<Resource<T>>(sql`
    SELECT * FROM ${sql.identifier(tableName)}
    WHERE ${whereClause}
    LIMIT ${limit}
  `);
  
  return resources;
};

// ANN-enhanced loader
const createANNLoader = <T>(
  db: DatabaseClient,
  tableName: string,
  embedder: Embedder
): Loader<T> => async (need, config) => {
  const { policyPushdown = [], limit = 100 } = config;
  
  // Embed the need
  const needEmbedding = await embedder.embed(need);
  
  // Compile policies to SQL
  const whereClause = compilePolicies(policyPushdown, need);
  
  // Two-phase: filter then rank by embedding distance
  const resources = await db.query<Resource<T>>(sql`
    WITH filtered AS (
      SELECT * FROM ${sql.identifier(tableName)}
      WHERE ${whereClause}
    )
    SELECT * FROM filtered
    ORDER BY embedding <-> ${needEmbedding}
    LIMIT ${limit}
  `);
  
  return resources;
};
```

### 4.3 Transformer Composition

```typescript
// Transformer placement strategy
type TransformerPlacement = 'index_time' | 'query_pre_filter' | 'query_post_filter';

interface TransformerDefinition<T> {
  name: string;
  placement: TransformerPlacement;
  transform: Transformer<T>;
}

// Index-time: normalize once, store normalized
const credentialNormalizer: TransformerDefinition<Provider> = {
  name: 'credential_normalizer',
  placement: 'index_time',
  transform: (provider) => ({
    ...provider,
    attributes: {
      ...provider.attributes,
      credentials: normalizeCredentials(provider.attributes.credentials),
    },
  }),
};

// Query-time pre-filter: expand user input
const concernExpander: TransformerDefinition<User> = {
  name: 'concern_expander',
  placement: 'query_pre_filter',
  transform: (need) => ({
    ...need,
    attributes: {
      ...need.attributes,
      concerns: expandConcerns(need.attributes.concerns),
      // "anxiety" → ["anxiety", "generalized_anxiety", "panic"]
    },
  }),
};

// Query-time post-filter: enrich with real-time data
const availabilityEnricher: TransformerDefinition<Provider> = {
  name: 'availability_enricher',
  placement: 'query_post_filter',
  transform: async (provider, context) => ({
    ...provider,
    metadata: {
      ...provider.metadata,
      nextAvailable: await fetchNextAvailable(provider.id),
    },
  }),
};
```

---

## 5. Policy Engine

### 5.1 Policy Definition

```typescript
// Policy factory
type PolicyFactory<N, R> = (config: PolicyConfig) => Policy<N, R>;

interface PolicyConfig {
  key: string;
  required?: boolean;
  failureReason?: string;
}

// Built-in policy factories
const exactMatch = <N extends Need<unknown>, R extends Resource<unknown>>(
  config: PolicyConfig & { attribute: string }
): Policy<N, R> => (need, resource) => {
  const needValue = need.attributes[config.attribute];
  const resourceValue = resource.attributes[config.attribute];
  
  return {
    pass: needValue === resourceValue,
    key: config.key,
    reason: config.failureReason ?? `${config.attribute} does not match`,
  };
};

const setContains = <N extends Need<unknown>, R extends Resource<unknown>>(
  config: PolicyConfig & { needAttribute: string; resourceAttribute: string }
): Policy<N, R> => (need, resource) => {
  const needValue = need.attributes[config.needAttribute];
  const resourceSet = resource.attributes[config.resourceAttribute] as unknown[];
  
  return {
    pass: resourceSet.includes(needValue),
    key: config.key,
    reason: config.failureReason ?? `${config.needAttribute} not in ${config.resourceAttribute}`,
  };
};

const setOverlap = <N extends Need<unknown>, R extends Resource<unknown>>(
  config: PolicyConfig & { attribute: string; minOverlap?: number }
): Policy<N, R> => (need, resource) => {
  const needSet = new Set(need.attributes[config.attribute] as unknown[]);
  const resourceSet = resource.attributes[config.attribute] as unknown[];
  
  const overlap = resourceSet.filter(v => needSet.has(v)).length;
  const minRequired = config.minOverlap ?? 1;
  
  return {
    pass: overlap >= minRequired,
    key: config.key,
    reason: config.failureReason ?? `Insufficient overlap on ${config.attribute}`,
  };
};
```

### 5.2 Policy Pushdown (SQL Compilation)

```typescript
type SqlFragment = ReturnType<typeof sql>;

// Compile policy to SQL WHERE clause
const compilePolicyToSql = <N extends Need<unknown>>(
  policy: Policy<N, unknown>,
  need: N
): SqlFragment | null => {
  // Pattern match on policy type to generate SQL
  if (isExactMatchPolicy(policy)) {
    const value = need.attributes[policy.config.attribute];
    return sql`${sql.identifier(policy.config.attribute)} = ${value}`;
  }
  
  if (isSetContainsPolicy(policy)) {
    const value = need.attributes[policy.config.needAttribute];
    return sql`${value} = ANY(${sql.identifier(policy.config.resourceAttribute)})`;
  }
  
  if (isSetOverlapPolicy(policy)) {
    const values = need.attributes[policy.config.attribute] as unknown[];
    return sql`${sql.identifier(policy.config.attribute)} && ${values}`;
  }
  
  // Policy cannot be pushed down; evaluate in application
  return null;
};

// Compose multiple policies into WHERE clause
const compilePolicies = <N extends Need<unknown>>(
  policies: Policy<N, unknown>[],
  need: N
): SqlFragment => {
  const fragments = policies
    .map(p => compilePolicyToSql(p, need))
    .filter((f): f is SqlFragment => f !== null);
  
  if (fragments.length === 0) {
    return sql`TRUE`;
  }
  
  return sql.join(fragments, sql` AND `);
};
```

### 5.3 Policy Evaluation

```typescript
interface PolicyEvaluationResult {
  passed: boolean;
  results: PolicyResult[];
  failedPolicies: PolicyResult[];
}

const evaluatePolicies = <N, R>(
  policies: Policy<N, R>[],
  need: N,
  resource: R,
  options: { shortCircuit?: boolean } = {}
): PolicyEvaluationResult => {
  const results: PolicyResult[] = [];
  const failedPolicies: PolicyResult[] = [];
  
  for (const policy of policies) {
    const result = policy(need, resource);
    results.push(result);
    
    if (!result.pass) {
      failedPolicies.push(result);
      
      if (options.shortCircuit) {
        return { passed: false, results, failedPolicies };
      }
    }
  }
  
  return {
    passed: failedPolicies.length === 0,
    results,
    failedPolicies,
  };
};
```

---

## 6. Scoring System

### 6.1 Score Definition

```typescript
// Score factory
type ScoreFactory<N, R> = (config: ScoreConfig) => Score<N, R>;

interface ScoreConfig {
  key: string;
  explanations: ExplanationSet;
}

// Built-in score factories
const exactMatchScore = <N extends Need<unknown>, R extends Resource<unknown>>(
  config: ScoreConfig & { attribute: string }
): Score<N, R> => (need, resource, weight) => {
  const needValue = need.attributes[config.attribute];
  const resourceValue = resource.attributes[config.attribute];
  const matched = needValue === resourceValue;
  
  return {
    value: matched ? 1 : 0,
    weight,
    criteria: {
      key: config.key,
      matched,
      contribution: matched ? weight : 0,
      explanation: config.explanations,
    },
  };
};

const setOverlapScore = <N extends Need<unknown>, R extends Resource<unknown>>(
  config: ScoreConfig & { attribute: string }
): Score<N, R> => (need, resource, weight) => {
  const needSet = new Set(need.attributes[config.attribute] as unknown[]);
  const resourceSet = new Set(resource.attributes[config.attribute] as unknown[]);
  
  // Jaccard similarity
  const intersection = [...needSet].filter(v => resourceSet.has(v)).length;
  const union = new Set([...needSet, ...resourceSet]).size;
  const similarity = union > 0 ? intersection / union : 0;
  
  return {
    value: similarity,
    weight,
    criteria: {
      key: config.key,
      matched: similarity > 0,
      contribution: similarity * weight,
      explanation: config.explanations,
    },
  };
};

const numericProximityScore = <N extends Need<unknown>, R extends Resource<unknown>>(
  config: ScoreConfig & { attribute: string; maxDelta: number }
): Score<N, R> => (need, resource, weight) => {
  const needValue = need.attributes[config.attribute] as number;
  const resourceValue = resource.attributes[config.attribute] as number;
  
  const delta = Math.abs(needValue - resourceValue);
  const proximity = Math.max(0, 1 - delta / config.maxDelta);
  
  return {
    value: proximity,
    weight,
    criteria: {
      key: config.key,
      matched: proximity > 0.5,
      contribution: proximity * weight,
      explanation: config.explanations,
    },
  };
};
```

### 6.2 Score Aggregation

```typescript
type AggregationStrategy = 'weighted_sum' | 'weighted_average' | 'geometric_mean';

interface AggregationConfig {
  strategy: AggregationStrategy;
  normalizeWeights?: boolean;
}

const aggregateScores = (
  results: ScoreResult[],
  config: AggregationConfig
): { total: number; breakdown: Criteria[] } => {
  const { strategy, normalizeWeights = true } = config;
  
  const totalWeight = results.reduce((sum, r) => sum + r.weight, 0);
  const normalizer = normalizeWeights && totalWeight > 0 ? totalWeight : 1;
  
  switch (strategy) {
    case 'weighted_sum':
      return {
        total: results.reduce((sum, r) => sum + r.criteria.contribution, 0) / normalizer,
        breakdown: results.map(r => r.criteria),
      };
    
    case 'weighted_average':
      const weightedSum = results.reduce((sum, r) => sum + r.value * r.weight, 0);
      return {
        total: weightedSum / normalizer,
        breakdown: results.map(r => r.criteria),
      };
    
    case 'geometric_mean':
      const product = results.reduce((prod, r) => prod * Math.pow(r.value, r.weight), 1);
      return {
        total: Math.pow(product, 1 / normalizer),
        breakdown: results.map(r => r.criteria),
      };
  }
};
```

### 6.3 Database-Side Scoring

For scale, scoring can be pushed to SQL:

```typescript
const generateScoringSQL = <N extends Need<unknown>>(
  scores: Score<N, unknown>[],
  need: N,
  weights: Record<string, number>
): SqlFragment => {
  const terms: SqlFragment[] = [];
  
  for (const score of scores) {
    if (isExactMatchScore(score)) {
      const needValue = need.attributes[score.config.attribute];
      const weight = weights[score.config.key] ?? 1;
      terms.push(sql`
        CASE WHEN ${sql.identifier(score.config.attribute)} = ${needValue}
        THEN ${weight} ELSE 0 END
      `);
    }
    
    if (isSetOverlapScore(score)) {
      const needValues = need.attributes[score.config.attribute] as unknown[];
      const weight = weights[score.config.key] ?? 1;
      terms.push(sql`
        ${weight} * (
          SELECT COUNT(*)::float / GREATEST(
            array_length(${needValues}, 1) + array_length(${sql.identifier(score.config.attribute)}, 1) -
            (SELECT COUNT(*) FROM unnest(${needValues}) AS n WHERE n = ANY(${sql.identifier(score.config.attribute)})),
            1
          )
          FROM unnest(${needValues}) AS n
          WHERE n = ANY(${sql.identifier(score.config.attribute)})
        )
      `);
    }
  }
  
  return sql`(${sql.join(terms, sql` + `)})`;
};
```

---

## 7. Neural Network Layer

### 7.1 Network Architecture

The neural network is intentionally shallow to preserve explainability. Weights map directly to feature importance.

```typescript
interface MatchingNetwork {
  featureWeights: Record<string, number>;
  interactionWeights: Record<string, number>;  // "feature1:feature2" pairs
  bias: number;
}

interface NetworkSnapshot {
  version: string;
  architecture: 'linear' | 'linear_with_interactions';
  featureWeights: Record<string, number>;
  interactionWeights: Record<string, number>;
  bias: number;
  trainedAt: string;
  trainingStats: {
    examples: number;
    epochs: number;
    finalLoss: number;
  };
}
```

### 7.2 Forward Pass

```typescript
interface ForwardPass {
  output: number;
  activations: Record<string, number>;
}

const forward = (
  features: Record<string, number>,
  network: MatchingNetwork
): ForwardPass => {
  const activations: Record<string, number> = {};
  let sum = network.bias;

  // Linear combination with per-feature tracking
  for (const [feature, value] of Object.entries(features)) {
    const weight = network.featureWeights[feature] ?? 0;
    const contribution = value * weight;
    activations[feature] = contribution;
    sum += contribution;
  }

  // Pairwise interactions
  for (const [pair, weight] of Object.entries(network.interactionWeights)) {
    const [f1, f2] = pair.split(':');
    if (features[f1] && features[f2]) {
      const contribution = features[f1] * features[f2] * weight;
      activations[pair] = contribution;
      sum += contribution;
    }
  }

  // Sigmoid activation
  const output = 1 / (1 + Math.exp(-sum));

  return { output, activations };
};
```

### 7.3 Backward Pass

```typescript
const backward = (
  network: MatchingNetwork,
  features: Record<string, number>,
  predicted: number,
  target: number,
  learningRate: number,
  confidence: number
): MatchingNetwork => {
  const error = (predicted - target) * confidence;

  const newFeatureWeights = { ...network.featureWeights };
  for (const [feature, value] of Object.entries(features)) {
    const gradient = error * value;
    newFeatureWeights[feature] = (newFeatureWeights[feature] ?? 0) - learningRate * gradient;
  }

  const newInteractionWeights = { ...network.interactionWeights };
  for (const pair of Object.keys(network.interactionWeights)) {
    const [f1, f2] = pair.split(':');
    if (features[f1] && features[f2]) {
      const gradient = error * features[f1] * features[f2];
      newInteractionWeights[pair] -= learningRate * gradient;
    }
  }

  const newBias = network.bias - learningRate * error;

  return {
    featureWeights: newFeatureWeights,
    interactionWeights: newInteractionWeights,
    bias: newBias,
  };
};
```

### 7.4 Integration with Score System

```typescript
// Convert ScoreResults to neural network features
const scoreResultsToFeatures = (results: ScoreResult[]): Record<string, number> => {
  const features: Record<string, number> = {};
  
  for (const result of results) {
    features[result.criteria.key] = result.value;
  }
  
  return features;
};

// Neural network as a Score aggregator
const createNeuralScorer = (network: MatchingNetwork): Score<unknown, unknown> => 
  (need, resource, weight) => {
    // Assumes features are pre-computed
    const features = (resource as { _features: Record<string, number> })._features;
    const { output, activations } = forward(features, network);
    
    return {
      value: output,
      weight,
      criteria: {
        key: 'neural_aggregate',
        matched: output > 0.5,
        contribution: output * weight,
        explanation: {
          user: generateUserExplanation(activations),
          navigator: generateNavigatorExplanation(activations),
          provider: generateProviderExplanation(activations),
          debug: { activations },
        },
      },
    };
  };
```

---

## 8. Persistence Layer

### 8.1 Schema (Prisma)

```prisma
model Organization {
  id        String   @id @default(cuid())
  name      String
  createdAt DateTime @default(now())
  
  weightSnapshots WeightSnapshot[]
  outcomes        MatchOutcome[]
  policyConfigs   PolicyConfig[]
}

model WeightSnapshot {
  id                 String    @id @default(cuid())
  orgId              String
  modelVersion       String
  previousSnapshotId String?
  weights            Json      // NetworkSnapshot
  effectiveAt        DateTime
  createdAt          DateTime  @default(now())
  active             Boolean   @default(true)
  
  org                Organization   @relation(fields: [orgId], references: [id])
  previousSnapshot   WeightSnapshot? @relation("SnapshotLineage", fields: [previousSnapshotId], references: [id])
  childSnapshots     WeightSnapshot[] @relation("SnapshotLineage")
  
  @@index([orgId, modelVersion, active])
}

model MatchOutcome {
  id                       String   @id @default(cuid())
  orgId                    String
  needId                   String
  resourceId               String
  modelVersion             String
  weightSnapshotId         String
  matchedCategories        String[]
  scoreBreakdown           Json     // Criteria[]
  rating                   Int
  sessionCount             Int
  outcomeScore             Float
  timestamp                DateTime @default(now())
  processed                Boolean  @default(false)
  
  org                      Organization @relation(fields: [orgId], references: [id])
  
  @@index([orgId, timestamp])
  @@index([orgId, processed])
}

model PolicyConfig {
  id        String   @id @default(cuid())
  orgId     String
  key       String
  config    Json
  active    Boolean  @default(true)
  createdAt DateTime @default(now())
  
  org       Organization @relation(fields: [orgId], references: [id])
  
  @@unique([orgId, key])
}
```

### 8.2 Event Sourcing for Weights

```typescript
interface WeightEvent {
  id: string;
  type: 'outcome_recorded' | 'batch_trained' | 'preference_updated' | 'weight_reset';
  orgId: string;
  modelVersion: string;
  timestamp: Date;
  payload: unknown;
}

// Replay events to reconstruct historical state
const reconstructWeightsAt = async (
  orgId: string,
  targetTime: Date,
  db: DatabaseClient
): Promise<MatchingNetwork> => {
  const events = await db.weightEvents.findMany({
    where: {
      orgId,
      timestamp: { lte: targetTime },
    },
    orderBy: { timestamp: 'asc' },
  });
  
  let network = createDefaultNetwork();
  
  for (const event of events) {
    network = applyWeightEvent(network, event);
  }
  
  return network;
};
```

---

## 9. Caching Strategy

### 9.1 Score Cache

```typescript
interface ScoreCache {
  get(needId: string, resourceId: string): CachedScore | null;
  set(needId: string, resourceId: string, score: CachedScore): void;
  invalidateNeed(needId: string): void;
  invalidateResource(resourceId: string): void;
  invalidateOrg(orgId: string): void;
}

interface CachedScore {
  value: number;
  breakdown: Criteria[];
  computedAt: Date;
  weightSnapshotId: string;
}

// Redis implementation using sorted sets
class RedisScoreCache implements ScoreCache {
  constructor(private redis: RedisClient, private ttlSeconds: number = 3600) {}
  
  async get(needId: string, resourceId: string): Promise<CachedScore | null> {
    const key = `score:${needId}:${resourceId}`;
    const data = await this.redis.get(key);
    return data ? JSON.parse(data) : null;
  }
  
  async set(needId: string, resourceId: string, score: CachedScore): Promise<void> {
    const key = `score:${needId}:${resourceId}`;
    await this.redis.setex(key, this.ttlSeconds, JSON.stringify(score));
    
    // Add to sorted set for range queries
    await this.redis.zadd(`scores:${needId}`, score.value, resourceId);
  }
  
  async getTopScores(needId: string, limit: number): Promise<string[]> {
    return this.redis.zrevrange(`scores:${needId}`, 0, limit - 1);
  }
  
  async invalidateNeed(needId: string): Promise<void> {
    const pattern = `score:${needId}:*`;
    const keys = await this.redis.keys(pattern);
    if (keys.length > 0) {
      await this.redis.del(...keys);
    }
    await this.redis.del(`scores:${needId}`);
  }
}
```

### 9.2 Policy Cache (Bloom Filters)

```typescript
// Fast negative lookups for policy evaluation
interface PolicyBloomFilter {
  mightPass(needId: string, resourceId: string, policyKey: string): boolean;
  definitelyFails(needId: string, resourceId: string, policyKey: string): boolean;
  add(needId: string, resourceId: string, policyKey: string, passed: boolean): void;
}

// Use for "does provider X accept insurance Y?" style lookups
// False positives acceptable; false negatives are not
```

### 9.3 Cache Invalidation

```typescript
interface CacheInvalidator {
  onNeedUpdated(needId: string): Promise<void>;
  onResourceUpdated(resourceId: string): Promise<void>;
  onWeightsUpdated(orgId: string): Promise<void>;
  onPolicyConfigUpdated(orgId: string, policyKey: string): Promise<void>;
}

// Pub/sub based invalidation
const createInvalidator = (
  redis: RedisClient,
  cache: ScoreCache
): CacheInvalidator => ({
  async onNeedUpdated(needId) {
    await cache.invalidateNeed(needId);
    await redis.publish('cache:invalidate', JSON.stringify({ type: 'need', id: needId }));
  },
  
  async onResourceUpdated(resourceId) {
    await cache.invalidateResource(resourceId);
    await redis.publish('cache:invalidate', JSON.stringify({ type: 'resource', id: resourceId }));
  },
  
  async onWeightsUpdated(orgId) {
    await cache.invalidateOrg(orgId);
    await redis.publish('cache:invalidate', JSON.stringify({ type: 'org', id: orgId }));
  },
  
  async onPolicyConfigUpdated(orgId, policyKey) {
    await cache.invalidateOrg(orgId);
    await redis.publish('cache:invalidate', JSON.stringify({ type: 'policy', orgId, policyKey }));
  },
});
```

---

## 10. Multi-Tenancy

### 10.1 Weight Scoping

Every weight set is scoped to `(orgId, modelVersion)`:

```typescript
interface WeightScope {
  orgId: string;
  modelVersion: string;
}

// Cold start: impute from global weights
const getEffectiveWeights = async (
  scope: WeightScope,
  db: DatabaseClient,
  confidenceThreshold: number = 50
): Promise<MatchingNetwork> => {
  // Get org-specific weights
  const orgSnapshot = await db.weightSnapshots.findFirst({
    where: { orgId: scope.orgId, modelVersion: scope.modelVersion, active: true },
  });
  
  // Get global (pooled) weights
  const globalSnapshot = await db.weightSnapshots.findFirst({
    where: { orgId: 'GLOBAL', modelVersion: scope.modelVersion, active: true },
  });
  
  if (!orgSnapshot && !globalSnapshot) {
    return createDefaultNetwork();
  }
  
  if (!orgSnapshot) {
    return globalSnapshot!.weights as MatchingNetwork;
  }
  
  // Get confidence per feature
  const confidence = await db.$queryRaw<{ feature: string; confidence: number }[]>`
    SELECT feature, LEAST(1.0, COUNT(*)::float / ${confidenceThreshold}) as confidence
    FROM match_outcomes,
    LATERAL unnest(matched_categories) AS feature
    WHERE org_id = ${scope.orgId}
    AND timestamp > NOW() - INTERVAL '6 months'
    GROUP BY feature
  `;
  
  // Blend based on confidence
  return blendNetworks(
    globalSnapshot?.weights as MatchingNetwork ?? createDefaultNetwork(),
    orgSnapshot.weights as MatchingNetwork,
    Object.fromEntries(confidence.map(c => [c.feature, c.confidence]))
  );
};
```

### 10.2 Version Migration

```typescript
interface VersionMigration {
  fromVersion: string;
  toVersion: string;
  migrate: (network: MatchingNetwork) => MatchingNetwork;
}

const migrations: VersionMigration[] = [
  {
    fromVersion: '1.0.0',
    toVersion: '1.1.0',
    migrate: (old) => ({
      ...old,
      featureWeights: {
        ...old.featureWeights,
        newFeature: 1.0,  // New feature gets default
      },
    }),
  },
  {
    fromVersion: '1.1.0',
    toVersion: '2.0.0',
    migrate: (old) => {
      const { oldFeatureName, ...rest } = old.featureWeights;
      return {
        ...old,
        featureWeights: {
          ...rest,
          renamedFeature: oldFeatureName,  // Rename feature
        },
      };
    },
  },
];
```

---

## 11. Vault Integration

### 11.1 Zero-Knowledge Matching

The Vault executes matching locally. Therify sees patterns, not individual data:

```typescript
// What Therify receives (anonymized)
interface AnonymizedOutcome {
  orgId: string;
  matchedCategories: string[];  // Which features matched, not values
  score: number;
  outcomeSignal: number;        // Normalized rating
  confidence: number;           // Session count factor
}

// Vault-side: compute match, report categories only
const computeMatchInVault = (
  need: Need<unknown>,
  resource: Resource<unknown>,
  pipeline: MatchingPipeline
): { result: Recommendation<unknown>; anonymized: AnonymizedOutcome } => {
  const result = pipeline.match(need, resource);
  
  // Extract only category keys, not values
  const matchedCategories = result.breakdown
    .filter(c => c.matched)
    .map(c => c.key);
  
  return {
    result,
    anonymized: {
      orgId: need.attributes.orgId as string,
      matchedCategories,
      score: result.score,
      outcomeSignal: 0,   // Filled when user rates
      confidence: 0,       // Filled based on session count
    },
  };
};
```

### 11.2 Capability Interface

```typescript
interface VaultCapabilities {
  version: string;

  // Matching
  computeMatches(params: {
    resourceIds: string[];
    preferences?: PreferenceSet;
  }): Promise<Recommendation<unknown>[]>;
  
  explainMatch(params: {
    resourceId: string;
  }): Promise<ExplanationSet>;
  
  updatePreferences(prefs: PreferenceSet): Promise<void>;
  
  recordOutcome(outcome: {
    resourceId: string;
    rating: number;
    sessionCount: number;
    additionalSignals: Record<string, number>;
  }): Promise<void>;

  // Data portability
  exportData(scope: 'all' | 'matches' | 'preferences'): Promise<EncryptedArchive>;
  importData(archive: EncryptedArchive): Promise<void>;

  // Meta
  listCapabilities(): Promise<CapabilityManifest>;
  getVersion(): Promise<{ vault: string; model: string }>;
}
```

---

## 12. Therify Domain Implementation

### 12.1 Domain Types

```typescript
// Therify-specific need
interface MentalHealthNeed extends Need<'mental_health'> {
  attributes: {
    ethnicity: string;
    gender: string;
    communities: string[];
    concerns: string[];
    preferredModalities: string[];
    communicationStyle: string;
    sessionFormats: string[];
    insurance: string;
    state: string;
    // Sensitive (Vault-only)
    religiousContext?: string;
    politicalLeaning?: string;
  };
}

// Therify-specific resource
interface ProviderResource extends Resource<'mental_health'> {
  attributes: {
    ethnicity: string;
    gender: string;
    communities: string[];
    specialties: string[];
    modalities: string[];
    communicationStyle: string;
    sessionFormats: string[];
    insuranceAccepted: string[];
    licensedStates: string[];
    acceptingNewClients: boolean;
    // Enriched
    religiousContext?: string;
    politicalLeaning?: string;
  };
}
```

### 12.2 Policy Configuration

```typescript
const therifyPolicies: Policy<MentalHealthNeed, ProviderResource>[] = [
  // Hard constraints (must be pushed to database)
  exactMatch({
    key: 'accepting_clients',
    attribute: 'acceptingNewClients',
    failureReason: 'Provider not accepting new clients',
  }),
  
  setContains({
    key: 'licensed_in_state',
    needAttribute: 'state',
    resourceAttribute: 'licensedStates',
    failureReason: 'Provider not licensed in your state',
  }),
  
  setContains({
    key: 'accepts_insurance',
    needAttribute: 'insurance',
    resourceAttribute: 'insuranceAccepted',
    failureReason: 'Provider does not accept your insurance',
  }),
  
  setOverlap({
    key: 'session_format',
    attribute: 'sessionFormats',
    minOverlap: 1,
    failureReason: 'No matching session format available',
  }),
];
```

### 12.3 Scorer Configuration

```typescript
const therifyScores: Score<MentalHealthNeed, ProviderResource>[] = [
  exactMatchScore({
    key: 'ethnicity_match',
    attribute: 'ethnicity',
    explanations: {
      user: 'shares your cultural background',
      navigator: 'Exact ethnicity match',
      provider: 'Matched on shared ethnicity',
    },
  }),
  
  exactMatchScore({
    key: 'gender_match',
    attribute: 'gender',
    explanations: {
      user: 'matching gender identity',
      navigator: 'Gender identity match',
      provider: 'Matched on gender identity',
    },
  }),
  
  setOverlapScore({
    key: 'community_match',
    attribute: 'communities',
    explanations: {
      user: 'has experience with your communities',
      navigator: 'Community overlap (Jaccard)',
      provider: 'Connected to matched communities',
    },
  }),
  
  setOverlapScore({
    key: 'concern_match',
    attribute: 'concerns',
    explanations: {
      user: 'specializes in your areas of focus',
      navigator: 'Specialty/concern overlap',
      provider: 'Expertise aligns with member concerns',
    },
  }),
  
  setOverlapScore({
    key: 'modality_match',
    attribute: 'modalities',
    explanations: {
      user: 'uses your preferred therapeutic approach',
      navigator: 'Therapeutic modality alignment',
      provider: 'Modality match with member preference',
    },
  }),
  
  exactMatchScore({
    key: 'communication_style_match',
    attribute: 'communicationStyle',
    explanations: {
      user: 'has a matching communication style',
      navigator: 'Communication style alignment',
      provider: 'Communication style resonates',
    },
  }),
];
```

### 12.4 Pipeline Assembly

```typescript
const createTherifyPipeline = (config: {
  db: DatabaseClient;
  cache: ScoreCache;
  network: MatchingNetwork;
  orgId: string;
}): MatchingPipeline<MentalHealthNeed, ProviderResource> => {
  const { db, cache, network, orgId } = config;
  
  // Loader with policy pushdown and ANN
  const loader = createANNLoader<ProviderResource>(
    db,
    'providers',
    createProviderEmbedder()
  );
  
  // Compile policies for pushdown
  const pushdownPolicies = therifyPolicies.filter(canPushToSql);
  const applicationPolicies = therifyPolicies.filter(p => !canPushToSql(p));
  
  return {
    async match(need, options = {}) {
      const { limit = 10 } = options;
      
      // Check cache first
      const cached = await cache.getTopScores(need.id, limit);
      if (cached.length >= limit) {
        return Promise.all(cached.map(id => cache.get(need.id, id)));
      }
      
      // Stage 1: Load candidates with policy pushdown
      const candidates = await loader(need, {
        limit: 100,
        policyPushdown: pushdownPolicies,
      });
      
      // Stage 2: Evaluate remaining policies
      const passedPolicies = candidates.filter(resource => {
        const result = evaluatePolicies(applicationPolicies, need, resource);
        return result.passed;
      });
      
      // Stage 3: Score remaining candidates
      const scored = passedPolicies.map(resource => {
        const scoreResults = therifyScores.map(score => {
          const weight = network.featureWeights[score.config.key] ?? 1;
          const userMultiplier = getUserPreferenceMultiplier(need, score.config.key);
          return score(need, resource, weight * userMultiplier);
        });
        
        const { total, breakdown } = aggregateScores(scoreResults, {
          strategy: 'weighted_sum',
          normalizeWeights: true,
        });
        
        return {
          resource,
          score: total,
          breakdown,
        };
      });
      
      // Sort and limit
      const ranked = scored
        .sort((a, b) => b.score - a.score)
        .slice(0, limit)
        .map((s, i) => ({
          ...s,
          rank: i + 1,
          explanations: generateExplanations(s.breakdown),
        }));
      
      // Cache results
      for (const rec of ranked) {
        await cache.set(need.id, rec.resource.id, {
          value: rec.score,
          breakdown: rec.breakdown,
          computedAt: new Date(),
          weightSnapshotId: network.version,
        });
      }
      
      return ranked;
    },
  };
};
```

---

## 13. Implementation Roadmap

### Phase 1: Core Primitives

- [ ] Type system for Need, Resource, Policy, Score
- [ ] Policy factories (exactMatch, setContains, setOverlap)
- [ ] Score factories with explanation generation
- [ ] Score aggregation strategies
- [ ] Basic in-memory matching pipeline

### Phase 2: Data Layer

- [ ] PostgreSQL schema and indexes
- [ ] Policy pushdown (SQL compilation)
- [ ] pgvector integration for ANN
- [ ] Materialized views for common queries
- [ ] Database loader implementation

### Phase 3: Neural Network

- [ ] Forward pass with activation tracking
- [ ] Backward pass for weight updates
- [ ] Network serialization (JSON)
- [ ] Python parity implementation
- [ ] HuggingFace export

### Phase 4: Caching and Scale

- [ ] Redis score cache (sorted sets)
- [ ] Cache invalidation via pub/sub
- [ ] Policy bloom filters
- [ ] Staged retrieval funnel

### Phase 5: Multi-Tenancy

- [ ] Org-scoped weight storage
- [ ] Confidence-weighted imputation
- [ ] Version migration system
- [ ] Global weight pooling

### Phase 6: Vault Integration

- [ ] Capability interface
- [ ] Anonymized outcome reporting
- [ ] Local weight synchronization
- [ ] Zero-knowledge matching flow

### Phase 7: Therify Domain

- [ ] MentalHealthNeed and ProviderResource types
- [ ] Therify policy configuration
- [ ] Therify scorer configuration
- [ ] Pipeline assembly
- [ ] Care navigator and provider views

---

## Appendix A: Technology Stack

| Concern | Technology | Rationale |
|---------|------------|-----------|
| Primary store | PostgreSQL | Relational + vector support |
| Policy pushdown | SQL WHERE + GIN | Efficient set operations |
| ANN retrieval | pgvector (HNSW) | Sub-linear search |
| Score caching | Redis (sorted sets) | Range queries, TTL |
| Weight events | Postgres JSONB | Replay capability |
| Real-time updates | Postgres NOTIFY | Simple pub/sub |
| Runtime | Deno/Bun | Single binary distribution |
| Model registry | HuggingFace | Community standard |

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| **CoreMatch** | The general-purpose matching engine |
| **Need** | What is being matched against (the query) |
| **Resource** | A matchable candidate |
| **Loader** | Sources candidates from storage |
| **Transformer** | Enriches or normalizes data |
| **Policy** | Binary constraint (must pass) |
| **Score** | Soft ranking with attribution |
| **Criteria** | Explanation of a score component |
| **Vault** | User-controlled local runtime |
| **Imputation** | Blending global and org weights by confidence |

---

*Document Version: 2.0.0*
*Last Updated: December 2026*
*Architecture: CoreMatch General-Purpose Matching Engine*
