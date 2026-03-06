This research provided a comparative analysis of three
industrial anomaly detection methods: PaDiM, PatchCore, and
SPADE under both in-domain and cross-domain evaluation
protocol on the MVTec AD benchmark.
The result shows great performance of all three models in
in-domain settings, though significant degradation is observed
under cross-domain conditions. PatchCore scores highest in-
domain performance, having the best mean AUROC and AP
across categories. Though a shift of performance is observed
when evaluated on unseen categories, indicating sensitivity to
domain shift despite having a multi-layer memory representa-
tion.
SPADE displays comparatively better cross-domain robust-
ness, having the highest cross-domain AUROC and the rela-
tively smallest performance drop among all models evaluated.
This suggests that global feature matching may provide im-
proved stability when encountering unseen structural distribu-
tions. PaDiM was found very effective in homogeneous texture
categories, indicating sensitivity to distributional mismatch due
to Guassian model assumption and reduction of dimension.
In summary, the results indicate a large generalization gap
between in-domain and cross-domain settings, with average
performance degradation of over 35% for all models. The
results highlights major weakness of existing memory bank
and distribution-based anomaly detection approaches: their
vulnerability to category-specific feature manifolds, which
hinders their applicability to new domains.
From a deployment perspective, PatchCore is best suitable
for controlled industrial settings with stable product categories,
Fig. 6. Distribution of anomaly scores for normal and defective samples across PaDiM, SPADE, and PatchCore, illustrating varying degrees of class separability
and detection effectiveness.
whereas SPADE provides relatively better robustness for ap-
plications that involve the frequent addition of new object
categories. However, none of the evaluated methods fully
address cross-domain generalization, underscoring the need for
domain-invariant anomaly detection strategies.
