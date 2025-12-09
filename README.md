# presentation-test

# Defense Q&A - Potential Questions & Answers

_Realistic questions from examiners/moderators with strong answers_

---

## METHODOLOGY QUESTIONS

### Q1: Why did you choose XGBoost over other gradient boosting methods like LightGBM or CatBoost?

**Answer**:
"Great question. I chose XGBoost for three main reasons. First, XGBoost has excellent support for handling class imbalance through its `scale_pos_weight` parameter, which was crucial for our dataset where we have a 50-50 split but needed to ensure both classes were properly weighted. Second, XGBoost's regularization capabilities - both L1 and L2 - helped prevent overfitting, which is important when working with engineered features. And third, XGBoost is widely adopted in both industry and research, making it easier to reproduce and deploy."

---

## DECEPTIVELY SIMPLE QUESTIONS

_These sound basic but are designed to catch you off-guard. Think carefully before answering._

### "What kind of DDoS attack is this?"

**Why this is tricky**: Testing if you understand DDoS taxonomy vs what your research actually detects.

**Answer**:
"I need to clarify - there are different ways to classify DDoS attacks. If you're asking about the **network layer**, traditional taxonomy includes volumetric, protocol, and application-layer attacks. But my research doesn't classify by network layer because we're using **system profiling**, not network traffic. We see resource consumption, not packets.

What we're detecting are **authentication-flooding DDoS attacks** specific to EV charging infrastructure. CICEV2023 simulates attackers flooding with authentication requests - wrong IDs, wrong timestamps, or wrong credentials.

From our **detection perspective**, we classify binary: Attack vs Normal. The specific authentication vector doesn't matter because they all create similar resource exhaustion patterns.

So to answer: We're detecting **application-layer authentication-flooding DDoS** using **system-level behavioral signatures**."

---

### "What's the difference between XGBoost and Random Forest? Aren't they both decision trees?"

**Why this is tricky**: Testing if you truly understand your algorithm choice.

**Answer**:
"Both use decision trees, but fundamentally different approaches.

**Random Forest**: Builds trees **in parallel** independently. Random data subsets, random feature selection, majority vote. Trees fully grown.

**XGBoost**: Builds trees **sequentially** (boosting). Each new tree corrects errors of previous trees. Weighted sum. Trees shallower but more numerous.

**Why it matters**: XGBoost's sequential error correction is crucial. Early trees catch obvious attacks, later trees refine boundaries for subtle ones. That's why XGBoost hit 97.15% while Random Forest got 88.11%."

---

### "Why not just set thresholds on CPU usage instead of using machine learning?"

**Why this is tricky**: Makes your whole research sound overcomplicated.

**Answer**:
"Three key problems with thresholds:

**Problem 1**: What threshold? Fast-charging Tesla = high CPU (not attack). Slow DDoS throttled below threshold = IS attack. No single cutoff works.

**Problem 2**: Multi-dimensional. 75 features. Attack shows moderate CPU + moderate context switches + specific temporal pattern. The **combination** matters. You'd need 75 thresholds + interaction rules = basically hand-coding a decision tree, which ML automates.

**Problem 3**: Adaptation. Attackers learn thresholds and stay below them. ML retrains on new patterns.

ML learns complex boundaries across 75 dimensions, discovers interactions automatically, provides confidence scores, and adapts."

---

### "What's your dependent variable?"

**Why this is tricky**: Basic question testing terminology.

**Answer**:
"The dependent variable is the **binary class label**: Attack or Normal. Values: 0 (Normal) or 1 (Attack). Binary categorical. Training distribution: 50-50 balanced. Independent variables are the 75 engineered features from system profiling. This is **supervised binary classification**."

---

### "How do you know your model isn't just memorizing the training data?"

**Why this is tricky**: Testing if you have specific evidence from YOUR work.

**Answer**:
"Specific evidence against overfitting:

- **Train-test gap**: Training 98.2%, Test 97.15%. Gap of 1.05%. Memorization would show 100% train, much lower test.
- **Cross-validation**: 10-fold CV: 96.89% ± 0.41%. Low variance = consistent performance.
- **Regularization**: L2 lambda = 1.0, max depth = 12, learning rate = 0.02. Prevents overfitting.
- **Feature selection**: Reduced from 100+ to 75 features.

Real concern: simulation to real-world. Model might 'memorize' CICEV2023 patterns not in real stations. That's why cross-dataset validation is critical."

---

### "What's the difference between accuracy and precision?"

**Why this is tricky**: Testing metric understanding beyond just numbers.

**Answer**:
"**Accuracy** (97.15%): Overall correctness. (TP + TN) / Total.

**Precision** (97.66%): When we SAY 'attack', how often are we right? TP / (TP + FP). When model flags attack, it's real 97.66% of the time.

**Why it matters**: Precision = false alarm rate. 97.66% precision = 2.34% FPR = ~23 false alarms per 1000 sessions. Acceptable for security.

Also **Recall** (96.83%): When there IS an attack, how often do we catch it?

High precision + high recall = catch most attacks (96.83%) AND low false alarms (97.66%). Optimal balance."

---

### "Is this supervised or unsupervised learning?"

**Why this is tricky**: Obvious question with potential follow-up trap.

**Answer**:
"**Supervised learning.** We have labeled data (attack vs normal) and train on feature-to-label mapping. CICEV2023 provides ground-truth labels.

**Why not unsupervised?** Anomaly detection doesn't use labels. Less precise because 'anomaly' ≠ always 'attack'.

**Why I mention anomaly detection in paper?** As **complementary future enhancement** for zero-day attacks. Secondary system, not current implementation.

Current: Supervised. Future: Hybrid."

---

### "Why is your AUC so high? Shouldn't it be around 0.5?"

**Why this is tricky**: Testing ROC-AUC understanding.

**Answer**:
"AUC = 0.5 = random guessing (bad). Our 0.9970 = near-perfect discrimination (good, not suspicious).

**Why reasonable**: DDoS creates **very distinct signatures**. Context switches increase 10-50×, page faults 5-20×, IPC drops 50-80%. These are LARGE changes. AUC of 0.7 would be weird.

**When to suspect**: Data leakage (verified no leakage), too many features vs samples (75 features with 33K samples is fine), ambiguous problem (DDoS vs normal isn't ambiguous).

**Real question**: High on simulation. Will it stay high on real-world data? That's the validation needed."

---

## METHODOLOGY QUESTIONS

### Q2: You mentioned using Mutual Information for feature selection. Why not use other methods like recursive feature elimination or LASSO?

**Answer**:
"Good point. Mutual Information was chosen because it captures both linear and non-linear relationships between features and the target variable, which is important when dealing with system profiling data where relationships might not be linear. For example, the relationship between context switches and attack status might have threshold effects - normal up to a point, then suddenly indicative of attack.

Recursive Feature Elimination would work, but it's computationally expensive and model-dependent - the features selected might be optimal for one model but not another. Since I'm comparing three different models (XGBoost, Random Forest, SVM), I wanted a model-agnostic selection method.

LASSO is excellent for linear models but since I'm using tree-based methods, the L1 regularization in LASSO wouldn't directly apply. However, XGBoost has its own built-in regularization which serves a similar purpose.

The Mutual Information approach gave us a good balance - it's fast, model-agnostic, and captures complex relationships while reducing our feature space by 25% without significant accuracy loss."

---

### Q3: Your dataset only has 136 samples. Isn't that too small for machine learning?

**Answer**:
"That's a very valid concern, and I want to be transparent about this. You're right that 136 charging station sessions is relatively small by modern ML standards. However, there are several important clarifications.

First, each 'session' actually contains multiple time windows of data. When we aggregate the performance counters over time, we end up with 33,374 total samples after time-series expansion - that's the actual training set size. So while we have 136 unique charging stations, the temporal nature of the data gives us much more training material.

Second, the CICEV2023 dataset represents controlled experiments capturing specific attack patterns. The goal isn't necessarily to train on millions of samples, but to detect well-defined attack signatures in system behavior. Our cross-validation results show stable performance across folds, which suggests we're not overfitting despite the limited number of unique scenarios.

That said, you're absolutely right that this is a limitation. In my future work section, I specifically mention cross-dataset validation and real-world deployment testing because we need to verify that these patterns generalize to different environments, hardware configurations, and potentially new attack variants. The 136 sessions is sufficient for proof-of-concept, but not for production deployment."

---

### Q4: How did you determine the hyperparameters for XGBoost? Was this done systematically?

**Answer**:
"Yes, hyperparameter tuning was done systematically through a two-stage process. First, I did random search over a broad parameter space with 500 different combinations to identify promising regions. Then I used 5-fold cross-validation with grid search to fine-tune within those regions.

The key parameters I tuned were:

- Number of trees: tested 100, 300, 500, 700
- Max depth: tested 6, 8, 10, 12, 14
- Learning rate: tested 0.01, 0.02, 0.05, 0.1
- Subsample ratio: tested 0.7, 0.8, 0.85, 0.9
- L2 regularization lambda: tested 0.1, 0.5, 1.0, 2.0

The final configuration - 500 trees, depth 12, learning rate 0.02 - was chosen because it provided the best balance between cross-validation accuracy (96.89% ± 0.41%) and training time (54 seconds). Some configurations got slightly higher accuracy but took significantly longer, which wouldn't be practical for periodic model retraining.

I also monitored for overfitting by comparing training and validation performance across folds. The low standard deviation (0.41%) across folds indicates the model generalizes well and isn't overfitting to specific data splits."

---

## FEATURE ENGINEERING QUESTIONS

### Q5: Can you explain why temporal features are so important? Why not just use the raw metrics?

**Answer**:
"Excellent question - this is actually the core insight of my research. Let me explain with a concrete example.

Imagine a charging station's CPU cycles metric. At any single point in time, high CPU usage could mean either: (1) a legitimate rapid-charging session requiring heavy computation, or (2) a DDoS attack overwhelming the system. Just looking at the raw value, you can't tell the difference.

But attacks have distinct temporal signatures. A DDoS attack typically shows:

- Sudden spikes in resource usage (detected by our burst detection features)
- Sustained high levels over time (captured by rolling statistics)
- Rapid fluctuation patterns (captured by rate of change features)
- Time-lagged correlations (captured by lag features)

Our ablation study confirmed this - when we removed temporal features, accuracy dropped by 5.92%, the largest drop of any feature group. Base metrics alone only achieved 78.34% accuracy.

So temporal features transform static snapshots into behavioral patterns. We're not just asking 'is CPU usage high?' but rather 'is CPU usage behaving in a way consistent with an attack?' That's why they're crucial."

---

### Q6: You created interaction features like IPC × Branch Miss Rate. How did you decide which interactions to create?

**Answer**:
"Good question. The interaction features weren't chosen randomly - they're based on understanding how system performance degrades under attack.

IPC (Instructions Per Cycle) measures CPU efficiency. Branch Miss Rate measures prediction errors in code execution. Under normal conditions, these might be somewhat independent - you could have low IPC due to memory-bound tasks, or high branch misses due to complex control flow.

But under DDoS attack, there's a specific pattern: attackers flood the system with requests, causing both IPC to drop (CPU is switching contexts constantly instead of doing useful work) AND branch misses to increase (unpredictable code paths due to handling attack traffic). The interaction term captures this coupled degradation.

Similarly, Context Switch Rate × Page Faults captures how memory thrashing correlates with task switching under attack load.

I didn't create all possible interactions because that would lead to feature explosion and overfitting. Instead, I focused on domain-knowledge-driven interactions that make sense from a systems perspective. The ablation study showed these interaction features contributed 1.37% accuracy improvement, validating the approach.

In future work, automated interaction detection methods like symbolic regression could help discover additional meaningful interactions."

---

### Q7: Your Z-score burst detection - isn't this sensitive to the window size you chose?

**Answer**:
"Absolutely, and that's a limitation I should acknowledge. The Z-score calculation depends on the rolling window size (3, 5, and 10 time steps in my case), and these were chosen empirically rather than through rigorous optimization.

I tested different window sizes during feature engineering:

- Very small windows (1-2 steps) were too noisy - every small fluctuation looked like a burst
- Very large windows (15+ steps) were too smooth - they missed actual attack onset
- The 3/5/10 combination gave good coverage: small windows catch rapid spikes, large windows detect sustained anomalies

However, you're right that this is somewhat arbitrary. The optimal window size might vary depending on:

- Attack speed (slow-rate vs flash DDoS)
- Charging station hardware specs (faster systems might need smaller windows)
- Network conditions

In my future work, I'd want to either:

1. Do grid search over window sizes as hyperparameters
2. Use adaptive windowing that adjusts based on recent variance
3. Apply wavelet transforms which naturally handle multiple time scales

For this proof-of-concept, the empirical windows worked well, but for production deployment, more rigorous window optimization would be needed."

---

## RESULTS & EVALUATION QUESTIONS

### Q8: Your false negative rate is 3.17%. In a security system, isn't missing even 3% of attacks too risky?

**Answer**:
"You're absolutely right to be concerned about this. In cybersecurity, false negatives are often more dangerous than false positives because an undetected attack can cause real damage.

Let me provide context and my plan for addressing this:

First, the 3.17% FN rate means we catch 96.83% of attacks, which is good but not perfect. When I analyzed the 549 missed attacks, I found two patterns:

1. **Early-stage attacks (73%)**: Most false negatives occurred in the first 3-5 time windows before attack traffic built up enough to create distinct signatures. This suggests we need better early warning features.

2. **Low-and-slow attacks (27%)**: Sophisticated attacks that throttle traffic to stay below detection thresholds. These are harder to catch with resource-based features alone.

For production deployment, I'd recommend a multi-layered approach:

- Use model stacking: XGBoost as primary detector, but also run a lightweight neural network as secondary validation
- Implement threshold tuning: operators can lower the detection threshold from 0.5 to 0.3 for high-security scenarios, trading false positives for better attack detection
- Add network-level monitoring as complementary defense: our system profiling catches system-level attacks, network analysis catches traffic-level attacks

In the ROC analysis, we can achieve 98.5% recall by accepting 4.2% FPR instead of 2.49%. For critical infrastructure, that might be an acceptable trade-off.

The key is that this shouldn't be the only security layer - it's part of defense in depth."

---

### Q9: You show 97.15% accuracy, but how does this compare to simply using existing intrusion detection systems?

**Answer**:
"That's an excellent question about practical relevance. Let me compare to existing approaches:

**Traditional IDS (like Snort, Suricata)**: These are signature-based network IDS that look for known attack patterns in network traffic. They're fast but:

- Only catch known attacks (signature database needs constant updates)
- EVCS are resource-constrained - running full packet inspection adds 10-15% CPU overhead
- DDoS attacks can be polymorphic, changing signatures to evade detection

**Deep Learning IDS (from Anli et al.)**: Achieved 93.87% accuracy on the same dataset. Better than traditional IDS but:

- Requires GPU or high-end CPU (not available on charging stations)
- 8.7 MB model vs our 2.3 MB
- Training time 3.4× longer
- Harder to interpret (black box vs XGBoost feature importance)

**Our system profiling approach**:

- Detects attack behavior regardless of signature (behavioral vs pattern matching)
- Minimal overhead (1.62ms inference, <1% CPU)
- Runs on embedded hardware
- Catches attacks that pass network-level defenses

The key advantage is we're monitoring system behavior, not network traffic. Even if an attacker crafts packets to bypass network IDS, they can't hide the resource consumption impact. That's a fundamentally different detection surface.

So 97.15% isn't just about the number - it's about achieving high accuracy in a way that's actually deployable on constrained EVCS hardware."

---

### Q10: Your ROC-AUC is 0.9970. That seems almost too good to be true. Could there be data leakage?

**Answer**:
"I'm glad you asked this because data leakage is a serious concern in ML research, and skepticism about very high metrics is healthy.

I took several precautions to prevent leakage:

1. **Strict train-test split**: Stratified 80-20 split with no overlap. I verified that charging station IDs in training don't appear in test.

2. **Feature engineering on training data only**: All normalization parameters (mean, std for Z-score) were calculated only on training data, then applied to test. No information from test set leaked into feature creation.

3. **Cross-validation**: 10-fold CV gave 96.89% ± 0.41%, very close to test performance (97.15%). If there was leakage, we'd expect huge discrepancy between CV and hold-out test.

4. **Temporal integrity**: Features like lag and rolling stats only use past data, never future data.

5. **No target encoding**: I didn't create any features that directly incorporate the attack/normal labels.

The reason for very high AUC is that attacks have quite distinct behavioral signatures in system profiling data. DDoS attacks cause:

- 10-50× increase in context switches
- 5-20× increase in page faults
- 50-80% drop in IPC

These are large, consistent changes. It's not that the model is overfitting - it's that attacks genuinely look very different from normal traffic at the system level.

That said, I acknowledge this is simulation data (CICEV2023). Real-world attacks might be more subtle, which is why I emphasize validation on actual charging station data as critical future work."

---

## DATASET & LIMITATIONS QUESTIONS

### Q11: Why did you combine three attack types (Wrong_ID, Wrong_CS_TS, Wrong_EV_TS) into one "Attack" class instead of multi-class classification?

**Answer**:
"Good question about the classification strategy. I made this choice for three main reasons:

**1. Practical deployment perspective**: In real-world operation, the immediate question operators need answered is: 'Is this session under attack or not?' The specific attack vector matters for forensics and mitigation, but the first priority is binary detection.

**2. Class imbalance issues**: With binary classification, I have 68 normal vs 68 attack sessions (balanced). If I split attacks into three classes, I'd have 68 normal vs ~22-23 per attack type. That severe imbalance would require more aggressive SMOTE and risk overfitting on the minority attack classes.

**3. Limited samples per attack type**: With only 22-23 samples per attack variant, there's not enough data to reliably learn the subtle differences between attack types. The system-level signatures (CPU, memory usage) might be quite similar across different attack vectors.

However, you're right that multi-class classification would provide more information. In future work with more data, I'd like to:

- Train a hierarchical classifier: first binary (attack/normal), then if attack, classify type
- Use one-vs-rest approach with separate specialized models per attack type
- Apply transfer learning from binary model to multi-class variants

For this proof-of-concept with limited data, binary classification was the safer, more robust choice. But I definitely see value in attack type classification for threat intelligence."

---

### Q12: The CICEV2023 dataset is simulated. How confident are you that results will transfer to real charging stations?

**Answer**:
"This is probably the most critical limitation of my research, and I want to be completely transparent about it.

You're right - CICEV2023 is simulation data generated in a controlled Python environment. This raises several concerns:

**What might NOT transfer well:**

1. Real charging stations have diverse hardware (ARM, x86, RISC-V) - performance counter semantics might differ
2. Real-world attacks might be more sophisticated than simulated ones
3. Environmental factors (temperature, power fluctuations) could create noise
4. Legitimate usage patterns might be more varied than simulation

**What SHOULD transfer reasonably well:**

1. The fundamental principle - attacks consume resources - is hardware-independent
2. Temporal patterns of attack buildup are attack-behavior-driven, not simulation-specific
3. The feature engineering methodology is generalizable even if specific thresholds need adjustment

**My confidence level and mitigation plan:**

I'm about 70-75% confident the approach will work in real settings, but with expected performance degradation:

- Accuracy might drop from 97% to 90-93% due to real-world noise
- False positive rate might increase as legitimate load varies more
- Some features might need reweighting for different hardware

This is why I emphasize in my future work:

1. **Cross-dataset validation**: Test on other datasets like UNSW-NB15 or real EVCS logs if available
2. **Pilot deployment**: Partner with a charging network for small-scale testing on 5-10 stations
3. **Transfer learning**: Use simulation data for pre-training, fine-tune on small amounts of real data
4. **Continuous learning**: Model should update as it sees real traffic patterns

Bottom line: This research provides a strong foundation and proves the concept, but I absolutely agree we need real-world validation before claiming production readiness."

---

### Q13: You mentioned deployment on embedded systems, but didn't test on actual embedded hardware. How do you know it will work?

**Answer**:
"You're absolutely right that I haven't done actual embedded deployment testing, and that's a gap I should address.

What I CAN say based on the research:

**Model size**: 2.3 MB fits easily in most embedded systems (typical EVCS has 1-2 GB RAM)

**Inference time**: 1.62ms per sample was measured on Google Colab (Intel Xeon CPU). Embedded ARM Cortex-A cores are slower, so I'd estimate:

- Raspberry Pi 4 (ARM Cortex-A72): ~3-5ms
- Industrial embedded board: ~5-8ms  
  Still well within real-time requirements (charging sessions span minutes to hours)

**Memory overhead**: Feature engineering buffers need ~5-8 MB. Total memory footprint ~10 MB, which is <1% of available RAM.

**CPU overhead**: XGBoost inference is mostly sequential comparisons (tree traversal), not floating point intensive. Should be <2% CPU load.

**What I CANNOT say without testing:**

- Battery impact on embedded devices
- Thermal behavior under sustained operation
- Actual latency on specific EVCS hardware platforms
- Compatibility with real-time OS constraints

In future work, I'd propose:

1. Benchmark on Raspberry Pi as proof-of-concept
2. Profile on actual EVCS development boards (if accessible)
3. Implement edge optimization: quantization (INT8 instead of FP32), tree pruning
4. Compare edge inference vs offload-to-cloud architectures

For now, based on model size and computational complexity analysis, I'm confident it's feasible, but you're right that empirical validation on target hardware is needed before deployment claims."

---

## COMPARISON & ALTERNATIVES QUESTIONS

### Q14: Why not just use anomaly detection instead of supervised classification?

**Answer**:
"That's a very interesting question, and anomaly detection was actually something I considered early on. Let me explain why I went with supervised classification instead:

**Anomaly detection advantages:**

- Don't need labeled attack data
- Can detect novel, zero-day attacks
- Simpler to deploy initially

**Why I chose supervised classification:**

1. **Labeled data availability**: CICEV2023 provides labeled attack scenarios. It would be wasteful not to use those labels.

2. **False positive control**: Unsupervised anomaly detection tends to have high false positives because 'anomaly' doesn't always mean 'attack'. A charging station might have anomalous behavior due to:

   - Software update running
   - Unusual but legitimate high-power charging
   - Hardware maintenance mode

   With supervised learning, the model learns what attack anomalies look like vs normal anomalies.

3. **Interpretability**: With classification, I can analyze feature importance and understand what pattern the model associates with attacks. With anomaly detection, unusual is unusual - less insight into why.

4. **Validated attack patterns**: The simulated attacks in CICEV2023 represent known DDoS vectors. For these known threats, supervised learning is more precise.

**Hybrid approach for future work:**

I do see value in combining both:

- Supervised XGBoost for known attack types (primary detector)
- One-class SVM or Isolation Forest for anomaly detection (secondary, catches novel attacks)
- Flag samples that XGBoost classifies as normal but anomaly detector flags - these could be zero-day attacks

So your intuition is good - anomaly detection has a role, but for this specific problem with labeled data targeting known attacks, supervised learning is more appropriate as the primary method."

---

### Q15: Have you compared your approach with deep learning architectures like LSTMs or CNNs for time-series?

**Answer**:
"Great question. I did implement a Feed-Forward Neural Network based on Anli et al.'s work, but you're right that LSTM or CNN architectures designed for time-series might be worth exploring.

**Why I didn't use LSTM/CNN in this work:**

1. **Data structure**: Our features are already engineered aggregations (rolling means, rate of change). We've pre-processed the temporal information. LSTMs work best on raw sequential data where the model learns temporal patterns. Since we already extracted those patterns, LSTM might not add much.

2. **Sample size**: LSTMs typically need more data to train effectively (thousands to millions of sequences). With 136 charging station sessions, we risk overfitting with deep recurrent networks.

3. **Computational cost**: LSTM inference is more expensive than tree-based methods - each time step requires matrix multiplications. For embedded deployment, this matters.

4. **Interpretability**: Tree-based models give clear feature importance. With LSTM, understanding what temporal patterns matter is harder.

**What LSTM/CNN might offer:**

- **LSTM**: Could potentially discover temporal patterns we missed in feature engineering. Might be better at variable-length attack sequences.

- **1D CNN**: Could learn local temporal patterns using convolutions over time windows. Might capture short-term attack signatures efficiently.

**Future work proposal:**

I'd like to test LSTM as part of an ensemble:

- XGBoost on engineered features (fast, interpretable baseline)
- LSTM on raw time-series (catches patterns we missed)
- Ensemble combining both

Preliminary research (Basnet & Ali) suggests deep learning can work but offers marginal improvement (~2-3%) at significant computational cost. For this application, the 97.15% accuracy with XGBoost seems like a good pragmatic trade-off, but I'm open to deep learning if the accuracy gain justifies the resource cost in production scenarios."

---

## PRACTICAL IMPLEMENTATION QUESTIONS

### Q16: How would you handle model updates in deployment? You can't retrain on every charging station.

**Answer**:
"Excellent practical question. Here's my proposed architecture for model maintenance:

**Centralized training, distributed inference:**

1. **Edge inference**: Each charging station runs the XGBoost model locally (2.3 MB, 1.62ms latency)

2. **Data collection**: Stations log performance counters + operator-confirmed attack labels (opt-in, privacy-preserving)

3. **Central retraining**:

   - Cloud server aggregates data from multiple stations quarterly
   - Retrain model on combined data (54 seconds training time scales well)
   - Validate on held-out stations before deployment

4. **Model distribution**: Push updated model via existing firmware update mechanism

**Handling privacy concerns:**

- Only send aggregated statistics, not raw charging data
- Differential privacy for contributed samples
- Stations can opt-out of data sharing while still receiving model updates

**Online learning possibility:**

For stations that opt-in, we could implement:

- Incremental gradient boosting (add new trees to existing model)
- Trigger retraining when detection confidence drops below threshold
- A/B testing: run old and new models in parallel, compare performance

**Fallback mechanism:**

If model update fails or causes issues:

- Stations revert to previous model version automatically
- Alert central ops team
- Investigate failures before wider rollout

This is similar to how antivirus software updates signatures, but instead of virus definitions, we're updating gradient boosting weights. The key is balancing model freshness with deployment stability."

---

### Q17: What happens if an attacker knows your system is deployed and tries to evade it?

**Answer**:
"This is a critical adversarial robustness question, and I'll be honest - it's a limitation of my current work that I haven't tested adversarial scenarios.

**Potential evasion strategies an attacker might try:**

1. **Slow-rate attacks**: Throttle traffic to stay below resource spike thresholds

   - Our temporal features might still catch this over longer windows
   - But effectiveness untested

2. **Mimicry attacks**: Craft attack traffic to mimic normal resource patterns

   - Very difficult because attacker can't control how OS schedules attack processes
   - Would require kernel-level access

3. **Poisoning attacks**: If attacker can compromise data collection, inject false normal examples during retraining
   - Mitigated by requiring operator confirmation of attack labels
   - But still a risk

**Defense strategies I'd implement:**

1. **Moving target defense**: Vary feature extraction parameters periodically (window sizes, thresholds) so attacker can't tune their evasion
2. **Ensemble diversity**: Run multiple models with different feature sets. Evading one doesn't evade all.

3. **Behavioral baselining**: Maintain per-station normal profiles. Anomaly from baseline triggers additional scrutiny even if model says "normal".

4. **Human-in-the-loop**: For borderline cases (confidence 40-60%), flag for operator review rather than auto-action.

**Adversarial robustness testing needed:**

I'd want to:

- Simulate adversarial examples (FGSM, PGD attacks on feature space)
- Test against adaptive attackers who know model architecture
- Measure degradation under evasion attempts

Bottom line: Current model assumes non-adaptive attackers. For production, adversarial hardening is essential. This is explicitly in my future work section because I recognize it as a critical gap."

---

### Q18: How do you ensure this doesn't create more problems than it solves with false positives disrupting legitimate users?

**Answer**:
"This is THE operational question - you're absolutely right that a security system that annoys users constantly with false alarms will just get disabled.

**Current false positive situation:**

- 2.49% FPR = ~25 false alarms per 1000 sessions
- That's about 1 in 40 legitimate users getting flagged

**Multi-level response strategy to minimize user impact:**

**Level 1 (Confidence 50-70%): Silent monitoring**

- Log the event
- Increase sampling frequency for detailed monitoring
- No impact on user - charging continues normally
- Ops team reviews logs later

**Level 2 (Confidence 70-85%): Soft alert**

- Inform user of "potential issue" without alarm language
- Slightly reduce charging rate as precaution
- Capture extended telemetry for forensics
- Most users won't even notice

**Level 3 (Confidence 85-95%): Active response**

- Alert operator for manual verification
- Temporarily queue new requests from this source
- Existing session continues but monitored
- Ops team can override false positives quickly

**Level 4 (Confidence >95%): Active defense**

- Only at very high confidence
- Rate-limit or temporarily block session
- Alert security team for incident response
- Log everything for investigation

**Continuous calibration:**

Monitor real-world FPR and adjust thresholds:

- If FPR >\u003e 3%, increase confidence thresholds
- If FPR \u003c 1% but FNR increases, consider lowering thresholds
- Per-station calibration for different usage patterns

**User feedback loop:**

Allow operators to mark false positives:

- "This was a legitimate session"
- Feed back into retraining as hard negative examples
- Model learns to avoid that specific false positive pattern

The key philosophy: _when in doubt, favor availability over security, but increase monitoring_. Better to deeply monitor a suspicious session than block a legitimate user."

---

## FUTURE WORK QUESTIONS

### Q19: You mentioned federated learning in future work. How would that work for this application?

**Answer**:
"Great question! Federated learning is particularly interesting for EVCS because of privacy and distributed deployment.

**Why federated learning makes sense here:**

**Privacy**: Charging stations handle sensitive user data (when people charge, payment info, location). Sending this to central server for training raises privacy concerns. Federated learning trains locally, only shares model updates.

**Distributed deployment**: EV charging networks span multiple locations, operators, even countries. Each might want to benefit from collective learning without sharing raw data.

**Heterogeneous data**: Different stations see different attack patterns based on location, user base. Federated learning can learn from this diversity.

**Proposed architecture:**

1. **Local training**: Each station fine-tunes the global XGBoost model on its local data

   - Only needs a few samples per station
   - Captures station-specific patterns

2. **Gradient aggregation**: Instead of sharing data, stations share:

   - Tree split improvements
   - Leaf weight updates
   - Feature importance deltas

3. **Central aggregation**: Server averages updates from multiple stations

   - Weighted by data quality/quantity
   - Applies differential privacy noise for privacy guarantees

4. **Global model update**: Broadcast improved model back to all stations

**Challenges:**

- XGBoost isn't naturally federated (unlike neural networks with gradient descent)
- Would need to adapt existing federated boosting algorithms (e.g., SecureBoost)
- Communication overhead: multiple rounds of updates
- Handling stragglers: some stations might be offline
- Byzantine attacks: malicious stations sending bad updates

**Why I didn't implement this now:**

Federated learning is complex infrastructure. For proof-of-concept with simulation data, centralized training is simpler and sufficient. But for real-world deployment across multiple charging networks, federated learning would be valuable both for privacy and for learning from distributed patterns.

This is research direction for when we have actual multi-site deployment, not just single-dataset simulation."

---

### Q20: What would be your roadmap for taking this from research to production deployment?

**Answer**:
"Excellent question. Here's my realistic roadmap:

**Phase 1: Validation (3-6 months)**

1. Cross-dataset testing

   - Test on other datasets (UNSW-NB15, KDD Cup)
   - Verify generalization beyond CICEV2023

2. Embedded hardware benchmarking

   - Deploy on Raspberry Pi / ARM boards
   - Measure actual resource usage
   - Optimize for target platform

3. Adversarial testing
   - Simulate evasion attempts
   - Harden against adaptive attacks

**Phase 2: Pilot Deployment (6-12 months)**

1. Partner with charging network operator

   - Start with 5-10 volunteer stations
   - Shadow mode (log detections, don't act)
   - Compare against ground truth attacks

2. Collect real-world data

   - Normal operation patterns
   - Attack attempts (if any)
   - False positive analysis

3. Refine model
   - Retrain on real data
   - Adjust thresholds for operational requirements
   - Calibrate per-station baselines

**Phase 3: Production Rollout (12-18 months)**

1. Gradual expansion

   - Deploy to 50-100 stations
   - Monitor reliability and performance
   - A/B test against existing security measures

2. Operations setup

   - Train security analysts on system
   - Establish incident response procedures
   - Create false positive handling workflow

3. Integration
   - Connect with existing SIEM systems
   - Automate alerting and logging
   - Build operator dashboard

**Phase 4: Continuous Improvement (Ongoing)**

1. Regular model updates

   - Quarterly retraining on new data
   - Incorporate new attack patterns
   - Performance monitoring

2. Feature expansion

   - Add network-level features
   - Incorporate external threat intelligence
   - Explore additional sensors

3. Research advances
   - Integrate newer ML techniques
   - Federated learning for privacy
   - Explainable AI for regulatory compliance

**Success metrics:**

- \u003c 1% false positive rate in production
- \u003e 95% true positive rate
- \u003c 5ms inference latency on target hardware
- Zero successful attacks on protected stations
- Operator satisfaction \u003e 4/5

**Estimated timeline**: 18-24 months from research to production. Estimated cost: $200K-500K for pilot + engineering.

Biggest risk: Real-world validation might reveal the approach doesn't generalize. Mitigation: Hybrid approach with network monitoring as fallback."

---

## CLOSING THOUGHTS

**General Examiner Comment**: "Your research is solid, but ultimately this is a proof-of-concept on simulation data. What makes you confident this is worth pursuing further?"

**Answer**:

"That's fair, and I appreciate the directness. Let me tell you why I think this is worth pursuing:

**The problem is real and growing**: EV adoption is accelerating. Charging infrastructure is critical. DDoS attacks on IoT/cyber-physical systems are increasing. This isn't a hypothetical threat.

**Existing solutions are inadequate**: Network-based IDS miss system-level attacks. Deep learning is too resource-intensive for embedded deployment. Signature-based detection can't catch novel attacks.

**Our approach fills a gap**: System profiling-based detection is:

- Complementary to network monitoring
- Lightweight enough for embedded systems
- Behavioral, so catches signature-less attacks

**Results are promising**: 97.15% accuracy with 0.9970 AUC on benchmark dataset. Outperforms deep learning while being 3.4× faster. This suggests the fundamental approach is sound.

**Path to deployment is clear**: I've outlined specific next steps - cross-dataset validation, embedded testing, pilot deployment. These are achievable with industry partnership.

**Academic contribution**: Even if perfect production deployment isn't achieved, this research contributes:

- Methodology for system profiling-based DDoS detection
- Feature engineering framework for temporal behavior analysis
- Empirical evidence that lightweight ML can outperform deep learning

You're absolutely right that simulation results don't guarantee real-world success. But they provide strong enough evidence to warrant the next step: real-world validation.

I'm not claiming I've solved EVCS security. I'm claiming I've demonstrated a promising approach that deserves further investigation and pilot testing. That's what research is - incremental progress toward solving hard problems.

If someone asks me 'Should we deploy this tomorrow?' I'd say no. If they ask 'Should we invest in validating this approach?' I'd say absolutely yes."

---

## META-STRATEGY FOR DEFENSE

**How to handle questions you don't know:**

"That's a great question, and I'll be honest - I didn't explore that aspect in my research. Given more time, I would approach it by [reasonable speculation]. This could be valuable future work."

**How to handle criticism:**

"You raise an excellent point. You're right that [acknowledge the limitation]. In retrospect, I should have [what you'd do differently]. This is something I'll definitely address in follow-up work."

**How to handle hostile questioning:**

Stay calm. Acknowledge the concern. Distinguish between:

- Valid limitation of your work (admit it)
- Misunderstanding of your approach (clarify politely)
- Unreasonable expectation (set appropriate scope)

**Always end on strength:**

After admitting limitation: "That said, what this research DOES demonstrate is [your contribution]. And I believe that's a meaningful step forward."

---

Good luck twin! You got this! 💪🔥
