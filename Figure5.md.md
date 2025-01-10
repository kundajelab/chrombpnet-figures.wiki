# A. Modisco figure


  * Download TF-MODISCO objects for each celltype from ENCODE portal
  * Generate PWM matrices using [make_pwm_matrix.ipynb](https://github.com/kundajelab/chrombpnet-figures/blob/main/src/figures_factory/Fig5/make_pwm_matrix.ipynb)
  * Use PWM matrices to generate grid of motids [5a_motif_grid_ATAC.ipynb](https://github.com/kundajelab/chrombpnet-figures/blob/main/src/figures_factory/Fig5/5a_motif_grid_ATAC.ipynb)

# B. Marginal footprinting
  * Download 5 fold models from ENCODE portal for each celltype
  * Use scripts in src/figures_factory/Fig5/scripts/marginal_footprinting/ to generate marginal footprints. Input models in TSV format.
  * Run [5b_marginal_footprinting_motifs_atac.ipynb](https://github.com/kundajelab/chrombpnet-figures/blob/main/src/figures_factory/Fig5/5b_marginal_footprinting_motifs_atac.ipynb)  to generate plots

# C. Marginal footprinting  (IMR90 AP1-TEAD heterodimer)
  * Download IMR90 models from ENCODE portal and corresponding TF MODISCO object
  * Use TF MODISCO object and generate PWM matrices using [make_pwm_matrix.ipynb](https://github.com/kundajelab/chrombpnet-figures/blob/main/src/figures_factory/Fig5/make_pwm_matrix.ipynb) Run [5c_heterodimer_modisco_motif_make.ipynb](https://github.com/kundajelab/chrombpnet-figures/blob/main/src/figures_factory/Fig5/5c_heterodimer_modisco_motif_make.ipynb) on TF MODISCO object to get heterodimer figure.
  * [5c_heterodimers_coordinated_effect_atac-ap1-tead.ipynb](https://github.com/kundajelab/chrombpnet-figures/blob/main/src/figures_factory/Fig5/5c_heterodimers_coordinated_effect_atac-ap1-tead.ipynb) and [5c_heterodimers_syntax_ap1_tead_all_spacing_atac.ipynb](https://github.com/kundajelab/chrombpnet-figures/blob/main/src/figures_factory/Fig5/5c_heterodimers_syntax_ap1_tead_all_spacing_atac.ipynb) to get marginal footprints for heterdimer motif and simulate various spacing between AP1 and TEAD heterodimer. 

# D. Locus plot
  * Download relevant files from ENCODE portal - predictions and contribution scores for HEPG2 ATAC-seq ChromBPNet and corresponding ChIP-seq models
  * Use [5d_locus_plots_main_atac.ipynb](https://github.com/kundajelab/chrombpnet-figures/blob/main/src/figures_factory/Fig5/5d_locus_plots_main_atac.ipynb) to generate locus plot

# E. and F. CTCF TF ChIP BPNet versus ChromBPNet contribution scores

# G. TF ChIP BPNet versus ChromBPNet contribution scores