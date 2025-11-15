# Contributor Scoring System

## Overview
The contributor scoring system is the core mechanism for evaluating and compensating resource providers. It ensures that high-quality, reliable contributors are prioritized and rewarded, while poor performers are identified and potentially removed from the platform.

## Objectives

1. **Quality Assurance**: Ensure user workloads run on reliable, performant infrastructure
2. **Fair Compensation**: Pay contributors proportionally to their contribution quality
3. **Automated Management**: Minimize manual intervention in contributor evaluation
4. **Continuous Improvement**: Incentivize contributors to maintain and improve their resources
5. **Transparency**: Provide clear visibility into scoring criteria and calculations

## Scoring Methodology

### Overall Score Calculation

The overall contributor score is a weighted average of four sub-scores:

```
Overall Score = (
    Performance Score      × 0.40 +
    Reliability Score      × 0.30 +
    Availability Score     × 0.20 +
    Cost Efficiency Score  × 0.10
)

Range: 0-100 points
```

### 1. Performance Score (40% weight)

Measures how efficiently contributor resources execute workloads.

#### Metrics Collected
- **CPU Performance**: Based on benchmark scores (Geekbench, sysbench)
- **Memory Performance**: Read/write throughput, latency
- **Disk I/O**: Sequential/random read/write speeds (MB/s, IOPS)
- **Network Performance**: Bandwidth, latency, packet loss
- **GPU Performance** (if applicable): CUDA benchmarks, TFLOPs

#### Calculation

```python
# CPU Performance (0-25 points)
cpu_score = normalize(geekbench_score, min=1000, max=10000) * 25

# Disk I/O Performance (0-25 points)
disk_read_score = normalize(sequential_read_mbps, min=100, max=3000) * 12.5
disk_write_score = normalize(sequential_write_mbps, min=100, max=3000) * 12.5
disk_score = disk_read_score + disk_write_score

# Network Performance (0-25 points)
bandwidth_score = normalize(bandwidth_mbps, min=100, max=1000) * 15
latency_score = normalize(latency_ms, min=1, max=100, inverse=True) * 10
network_score = bandwidth_score + latency_score

# GPU Performance (0-25 points, if applicable)
gpu_score = normalize(gpu_benchmark_score, min=1000, max=20000) * 25

# Total Performance Score (0-100 points)
performance_score = (cpu_score + disk_score + network_score) / 3
# If GPU contributor, include GPU score
if has_gpu:
    performance_score = (cpu_score + disk_score + network_score + gpu_score) / 4
```

#### Testing Method
- **Initial Testing**: Run comprehensive benchmarks during 1-month testing period
- **Ongoing Testing**: Monthly performance checks using synthetic workloads
- **Real Workload Monitoring**: Continuously monitor actual workload performance

### 2. Reliability Score (30% weight)

Measures how dependable and error-free contributor resources are.

#### Metrics Collected
- **Uptime Percentage**: % of time node is reachable and healthy
- **Task Success Rate**: % of tasks completed without errors
- **Mean Time Between Failures (MTBF)**: Average time between failures
- **Error Rate**: % of requests resulting in errors
- **Data Integrity**: Storage corruption incidents

#### Calculation

```python
# Uptime Score (0-40 points)
uptime_score = uptime_percentage * 0.4  # 99.9% uptime = 39.96 points

# Task Success Rate (0-30 points)
task_success_score = task_success_rate * 0.3  # 99% success = 29.7 points

# MTBF Score (0-20 points)
# Higher MTBF is better; normalize to expected range
mtbf_hours = calculate_mtbf(failure_events)
mtbf_score = normalize(mtbf_hours, min=24, max=720) * 20  # 24h-720h range

# Error Rate Score (0-10 points)
# Lower error rate is better
error_rate_score = (1 - error_rate) * 10

# Reliability Score (0-100 points)
reliability_score = uptime_score + task_success_score + mtbf_score + error_rate_score
```

#### Failure Categories
- **Critical Failures** (5-10 point deduction):
  - Complete node failure > 1 hour
  - Data loss/corruption
  - Security breach

- **Major Failures** (2-5 point deduction):
  - Node failure 15-60 minutes
  - Multiple task failures (>5%)
  - Significant performance degradation

- **Minor Failures** (0.5-2 point deduction):
  - Transient errors
  - Brief downtime (<15 min)
  - Single task failures

### 3. Availability Score (20% weight)

Measures how consistently and promptly contributor resources are available for allocation.

#### Metrics Collected
- **Response Time**: Time to accept and start new workloads
- **Resource Availability %**: % of time resources are not fully allocated
- **Maintenance Windows**: Frequency and duration of planned downtime
- **Geographic Availability**: Latency from major regions

#### Calculation

```python
# Response Time Score (0-30 points)
# Lower response time is better
avg_response_time_seconds = calculate_avg_response_time()
response_score = normalize(avg_response_time_seconds, min=1, max=30, inverse=True) * 30

# Resource Availability Score (0-40 points)
# Percentage of time resources are available for new allocations
resource_availability_pct = available_hours / total_hours
availability_score = resource_availability_pct * 40

# Planned Maintenance Score (0-20 points)
# Fewer and shorter maintenance windows are better
maintenance_hours_per_month = sum(maintenance_window_durations)
maintenance_score = normalize(maintenance_hours_per_month, min=0, max=48, inverse=True) * 20

# Geographic Latency Score (0-10 points)
# Better latency from multiple regions
avg_global_latency_ms = calculate_avg_latency([us_east, us_west, eu, asia])
latency_score = normalize(avg_global_latency_ms, min=10, max=200, inverse=True) * 10

# Availability Score (0-100 points)
availability_score = response_score + availability_score + maintenance_score + latency_score
```

### 4. Cost Efficiency Score (10% weight)

Measures the value provided relative to the cost.

#### Metrics Collected
- **Price Point**: Contributor's requested compensation rate
- **Performance per Dollar**: Benchmark scores / cost
- **Market Comparison**: How pricing compares to market rates

#### Calculation

```python
# Market Rate Comparison (0-50 points)
# Contributors pricing at or below market rate score higher
market_rate = get_market_rate(resource_type)
contributor_rate = contributor_requested_rate
rate_ratio = market_rate / contributor_rate
market_score = min(rate_ratio * 50, 50)  # Cap at 50 points

# Performance per Dollar (0-50 points)
# Higher performance per dollar is better
performance_per_dollar = performance_score / (contributor_rate / market_rate)
ppd_score = normalize(performance_per_dollar, min=50, max=200) * 50

# Cost Efficiency Score (0-100 points)
cost_efficiency_score = market_score + ppd_score
```

**Note**: Contributors can set their own pricing within a min/max range defined by the platform.

---

## Testing Phase (First Month)

### Objective
Comprehensively evaluate new contributors before activating them for production workloads.

### Testing Schedule

#### Week 1: Baseline Assessment
- **Day 1-2**: Initial setup and configuration
  - Install node agent
  - Register resources
  - Configure networking
- **Day 3-7**: Baseline performance tests
  - CPU benchmarks (Geekbench, sysbench)
  - Memory benchmarks
  - Disk I/O benchmarks (fio)
  - Network benchmarks (iperf3)
  - GPU benchmarks (if applicable)

#### Week 2: Stress Testing
- **Continuous Load**: Run constant workload for 7 days
  - Simulate typical user workloads
  - Monitor resource usage
  - Track error rates
- **Spike Testing**: Sudden load increases
  - Measure response time
  - Check for failures under load
- **Endurance Testing**: Long-running tasks
  - 48-hour+ continuous tasks
  - Monitor for memory leaks, degradation

#### Week 3: Reliability Testing
- **Failure Recovery**: Simulate failures and measure recovery
  - Network interruptions
  - Process crashes
  - Resource exhaustion
- **Data Integrity**: Storage tests
  - Write/read verification
  - Checksum validation
  - Corruption detection
- **Multi-Tenancy**: Run multiple isolated workloads
  - Ensure proper isolation
  - No resource interference

#### Week 4: Real Workload Simulation
- **Production-Like Workloads**: Deploy actual user workloads (with consent)
  - Web applications
  - Data processing
  - ML training (if GPU)
- **Monitoring**: Collect real-world metrics
  - Latency, throughput
  - Error rates
  - User experience

### Evaluation Criteria

At the end of the 1-month testing period:

```python
# Minimum Thresholds for Activation
MINIMUM_OVERALL_SCORE = 70
MINIMUM_PERFORMANCE_SCORE = 65
MINIMUM_RELIABILITY_SCORE = 80
MINIMUM_AVAILABILITY_SCORE = 75

def evaluate_contributor(scores):
    if scores['overall'] < MINIMUM_OVERALL_SCORE:
        return "REJECTED", "Overall score too low"
    if scores['performance'] < MINIMUM_PERFORMANCE_SCORE:
        return "REJECTED", "Performance insufficient"
    if scores['reliability'] < MINIMUM_RELIABILITY_SCORE:
        return "REJECTED", "Reliability concerns"
    if scores['availability'] < MINIMUM_AVAILABILITY_SCORE:
        return "REJECTED", "Availability issues"

    # Additional checks
    critical_failures = count_critical_failures()
    if critical_failures > 0:
        return "REJECTED", f"{critical_failures} critical failures"

    major_failures = count_major_failures()
    if major_failures > 3:
        return "REVIEW", f"{major_failures} major failures - manual review needed"

    return "APPROVED", "All thresholds met"
```

### Outcomes
- **APPROVED**: Activate for production, assign initial tier (Bronze/Silver/Gold based on score)
- **REVIEW**: Manual review by platform admin, may approve with conditions
- **REJECTED**: Do not activate, provide feedback to contributor

---

## Ongoing Scoring & Monitoring

### Score Update Frequency
- **Real-Time Metrics**: Collected continuously (uptime, errors, latency)
- **Daily Aggregates**: Calculate daily scores, update trends
- **Weekly Reviews**: Automated review for anomalies or significant changes
- **Monthly Scoring**: Official monthly score used for tier assignment and payments

### Score Trends
Track score changes over time:
```python
score_trend = {
    'current_month': 85,
    'last_month': 82,
    'trend': '+3.7%',  # Improving
    'historical_avg': 83,
    'peak_score': 88,
    'lowest_score': 78
}
```

### Alerts & Notifications

#### For Contributors
- **Score Drop >5 points**: Notify contributor, show which metrics declined
- **Score Drop >10 points**: Warning, risk of suspension
- **Score <70**: Temporary suspension, resources not allocated to new workloads
- **Score Improvement**: Positive reinforcement, potential tier upgrade

#### For Platform
- **Multiple Contributors Declining**: Investigate platform-wide issues
- **Anomalous Behavior**: Investigate potential gaming/cheating
- **Regional Issues**: Identify geographic or network problems

---

## Contributor Tiers

Based on overall score, contributors are assigned to tiers with different benefits.

### Tier Definitions

| Tier | Score Range | Priority | Payment Bonus | Benefits |
|------|-------------|----------|---------------|----------|
| **Gold** | 90-100 | Highest | +20% | First choice for workloads, premium pricing, dedicated support |
| **Silver** | 80-89 | High | +10% | Preferred for workloads, standard pricing, priority support |
| **Bronze** | 70-79 | Normal | 0% | Standard workload allocation, standard pricing |
| **Probation** | 60-69 | Low | -10% | Reduced allocation, warning status, improvement plan required |
| **Suspended** | <60 | None | No payment | No workload allocation, must improve to reactivate |

### Tier Benefits Explained

#### Priority
Higher tier contributors get first pick for new workload allocations, ensuring better utilization and earnings.

#### Payment Bonus
- **Gold**: Earn 20% more per unit of resource usage
- **Silver**: Earn 10% more
- **Bronze**: Standard rate
- **Probation**: Earn 10% less (incentive to improve)

#### Support
- **Gold/Silver**: Dedicated support channels, faster response times
- **Bronze**: Standard support
- **Probation/Suspended**: Limited support

---

## Payment Calculation

### Monthly Payment Formula

```python
def calculate_monthly_payment(contributor):
    # 1. Calculate usage-based earnings
    usage_earnings = 0

    # Compute hours
    compute_hours = get_compute_hours(contributor)
    compute_rate = contributor.compute_rate  # e.g., $0.05/hour
    usage_earnings += compute_hours * compute_rate

    # Storage GB-hours
    storage_gb_hours = get_storage_gb_hours(contributor)
    storage_rate = contributor.storage_rate  # e.g., $0.001/GB-hour
    usage_earnings += storage_gb_hours * storage_rate

    # GPU hours (if applicable)
    if contributor.has_gpu:
        gpu_hours = get_gpu_hours(contributor)
        gpu_rate = contributor.gpu_rate  # e.g., $0.50/hour
        usage_earnings += gpu_hours * gpu_rate

    # 2. Apply tier bonus
    tier_bonus = get_tier_bonus(contributor.tier)
    earnings_with_bonus = usage_earnings * (1 + tier_bonus)

    # 3. Apply score multiplier (additional incentive)
    score_multiplier = min(contributor.overall_score / 80, 1.2)  # Cap at 1.2x
    final_earnings = earnings_with_bonus * score_multiplier

    # 4. Deduct any penalties (downtime, SLA violations)
    penalties = calculate_penalties(contributor)
    net_earnings = final_earnings - penalties

    return max(net_earnings, 0)  # Never negative
```

### Example Calculation

**Contributor Profile**:
- Tier: Silver (score: 85)
- Resources: 4 vCPU, 16GB RAM, 500GB SSD
- Rates: $0.04/compute-hour, $0.0008/GB-hour storage
- Usage: 500 compute hours, 360,000 GB-hours storage (500GB × 720 hours)

**Calculation**:
```
1. Base Earnings:
   Compute: 500 hours × $0.04 = $20.00
   Storage: 360,000 GB-hours × $0.0008 = $288.00
   Total Base: $308.00

2. Tier Bonus (Silver +10%):
   $308.00 × 1.10 = $338.80

3. Score Multiplier (85 score → 1.0625x):
   $338.80 × 1.0625 = $359.98

4. Penalties: $0 (no incidents)

5. Final Payment: $359.98 (paid in USDT)
```

### Payment Schedule
- **Calculation Date**: 1st of each month for previous month
- **Review Period**: 2 business days
- **Payment Date**: 3rd business day of month
- **Currency**: USDT (Tether) on Ethereum or Polygon network

---

## Gaming Prevention

### Anti-Gaming Measures

1. **Randomized Testing**: Test contributors at random times, not predictable schedules
2. **Synthetic vs. Real Workloads**: Mix test workloads with real user workloads
3. **Cross-Validation**: Compare contributor metrics with peer averages
4. **Anomaly Detection**: Flag unusual patterns (sudden score jumps, inconsistent metrics)
5. **Manual Audits**: Random manual reviews of high-scoring contributors

### Suspicious Behavior Flags
- Score improvement >20 points in one month (investigate)
- Perfect scores (100) on all metrics (likely gaming)
- Metrics significantly better than hardware specs suggest
- Inconsistent performance between test and production workloads

### Consequences of Gaming
- **First Offense**: Warning, score reset, re-testing
- **Second Offense**: Suspension for 3 months
- **Third Offense**: Permanent ban from platform

---

## Contributor Dashboard

### What Contributors See

```
╔════════════════════════════════════════════════════════════╗
║              CONTRIBUTOR DASHBOARD                         ║
╠════════════════════════════════════════════════════════════╣
║  Overall Score: 85 / 100          Tier: Silver             ║
║  Trend: ↗ +3 pts                  Next Tier: Gold (5 pts)  ║
╠════════════════════════════════════════════════════════════╣
║  SCORE BREAKDOWN                                           ║
║  ┌────────────────────┬────────┬──────────┐               ║
║  │ Performance        │  88    │ ████████░░ │             ║
║  │ Reliability        │  90    │ █████████░ │             ║
║  │ Availability       │  78    │ ███████░░░ │ ⚠️          ║
║  │ Cost Efficiency    │  82    │ ████████░░ │             ║
║  └────────────────────┴────────┴──────────┘               ║
╠════════════════════════════════════════════════════════════╣
║  MONTHLY EARNINGS                                          ║
║  Base Earnings:        $308.00                             ║
║  Tier Bonus (+10%):    $30.80                              ║
║  Score Multiplier:     $21.18                              ║
║  Penalties:            $0.00                               ║
║  ────────────────────────────────                          ║
║  Total (USDT):         $359.98                             ║
╠════════════════════════════════════════════════════════════╣
║  RECOMMENDATIONS                                           ║
║  • Availability score is low - reduce downtime            ║
║  • Consider upgrading to Gold tier (5 more points)        ║
║  • Current utilization: 69% - good!                       ║
╚════════════════════════════════════════════════════════════╝
```

---

## Score Transparency

### Public Information
- Aggregate statistics (average score across all contributors)
- Score distribution (histogram)
- Tier distribution

### Private Information (Contributor Only)
- Individual score and breakdown
- Payment calculations
- Improvement recommendations
- Historical trends

### Platform Operator Information
- All scores and metrics
- Testing results
- Anomaly flags
- Manual review notes

---

## Continuous Improvement

### Quarterly Reviews
Every quarter, review the scoring algorithm:
1. Are the weightings appropriate? (40/30/20/10 split)
2. Are the thresholds fair? (minimum scores)
3. Are contributors gaming the system?
4. Are we incentivizing the right behaviors?

### Feedback Loop
- Collect feedback from contributors on fairness
- Analyze correlation between scores and actual user experience
- Adjust scoring criteria based on data

### Machine Learning (Future)
- Predictive scoring: Predict future contributor performance
- Anomaly detection: Automated detection of unusual patterns
- Dynamic weighting: Adjust weights based on current platform needs

---

## Summary

The contributor scoring system is designed to:
1. **Ensure Quality**: Only reliable, performant resources are used
2. **Fair Compensation**: Pay proportionally to contribution quality
3. **Transparency**: Clear criteria and calculations
4. **Continuous Monitoring**: Ongoing evaluation, not just one-time
5. **Incentivize Excellence**: Reward top performers with tiers and bonuses

This system is the backbone of the platform's quality assurance and creates a virtuous cycle where contributors are motivated to provide the best possible resources.
