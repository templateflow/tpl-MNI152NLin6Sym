# ICBM 152 Nonlinear Symmetric template, 6th generation

An average of 152 T1-weighted MRI scans from the International Consortium for Brain Mapping
(ICBM), registered linearly and then nonlinearly over six iterations to form a left-right
symmetric model, built at the Montreal Neurological Institute (MNI) for its registration package
`mni_autoreg`
(https://nist.mni.mcgill.ca/mni-icbm152-non-linear-6th-generation-symmetric-average-brain-stereotaxic-registration-model/).
FSL's documentation describes its MNI152 template (MNI152NLin6Asym in TemplateFlow) as the
asymmetric counterpart of this one.

## Participants

The MNI does not describe the subjects of this template beyond "152 T1-weighted MRI scans".
The history recorded in its MINC file shows an average of scans of 152 subjects of the MNI's ICBM
cohort (identifiers `mni_icbm_00100` to `mni_icbm_00350`, two files each).

The MNI describes the 152 subjects of its linear ICBM152 template, from the same project, as
normative young adults: 86 men and 66 women, aged 18 to 44 years (mean 25.0, SD 4.9)
(https://nist.mni.mcgill.ca/icbm-152lin/). Fonov et al. (2011) give the T1-weighted acquisition
of the ICBM's 152 young adults at the MNI (Mazziotta et al., 1995): Philips 1.5 T Gyroscan,
spoiled gradient echo, sagittal, 140 contiguous 1 mm slices, TR 18 ms, TE 10 ms,
flip angle 30°.

## Methods

The MNI describes the template as "linearly and non-linearly (6 iterations) transformed to form a
symmetric model in Talairach space" and cites Grabner et al. (2006) for its method. In that paper,
each scan is registered to the current model twice, as it is and flipped left to right, first
linearly with `mritotal` (Collins et al., 1994) and then nonlinearly with ANIMAL (Collins et al.,
1995), at finer scales as the iterations go on. The transformation of the flipped scan is flipped
back and averaged with the other, so that the model has no left-right asymmetry; the registered
scans are averaged into the next model, and the inverse of the average transformation is applied to
it, to control for biases of the registration. Intensities are clamped to the 0.1 to 99.9
percentile range and rescaled, then normalized to the model's median intensity. Grabner et al.
(2006) demonstrate the method on 153 scans of older adults of the OPTIMA study, with 11 iterations;
the MNI does not describe the schedule of the six iterations of this template.

Louis Collins made the brain mask semi-automatically. Its holes are filled, so it is one
connected volume that includes non-brain tissue such as the CSF of the ventricles. The head mask
covers the whole head; `mni_autoreg` needs it for nonlinear registration.

## Files

The files come from the MNI's NIfTI distribution (`mni_icbm152_nl_VI_nifti.zip`), already in RAS
orientation. `scripts/sanitize.py` rescaled the T1w to a maximum of 10000 and stored it as int16,
stored the masks as uint8 with the same voxel values, and labelled their coordinates as MNI152
space (NIfTI sform and qform codes 4).

| Files | Content |
|---|---|
| `res-1` `T1w` | The average, at 1 mm (193 × 229 × 193 voxels) |
| `res-1` `desc-brain_mask` | Brain mask, including the CSF of the ventricles |
| `res-1` `desc-head_mask` | Head mask |
| `res-2` `desc-eye_mask` | The MNI's eye mask, on its own 1 mm grid over the front of the head (197 × 103 × 74 voxels): 1 for the orbits, the face and the air around them, 0 for the brain inside that box |

## License

The template is distributed under the MNI's copyright notice (`LicenseRef-HPND-MNI`, in `LICENSE`).

## References

- Collins DL, Neelin P, Peters TM, Evans AC (1994). Automatic 3D intersubject registration of MR
  volumetric data in standardized Talairach space. J Comput Assist Tomogr 18(2):192-205.
  https://doi.org/10.1097/00004728-199403000-00005
- Collins DL, Holmes CJ, Peters TM, Evans AC (1995). Automatic 3-D model-based neuroanatomical
  segmentation. Hum Brain Mapp 3(3):190-208. https://doi.org/10.1002/hbm.460030304
- Fonov V, Evans AC, Botteron K, Almli CR, McKinstry RC, Collins DL (2011). Unbiased average
  age-appropriate atlases for pediatric studies. NeuroImage 54(1):313-327.
  https://doi.org/10.1016/j.neuroimage.2010.07.033
- Grabner G, Janke AL, Budge MM, Smith D, Pruessner J, Collins DL (2006). Symmetric atlasing and
  model based segmentation: an application to the hippocampus in older adults. In: Medical Image
  Computing and Computer-Assisted Intervention, MICCAI 2006. Lect Notes Comput Sci 4191:58-66.
  https://doi.org/10.1007/11866763_8
- Mazziotta JC, Toga AW, Evans A, Fox P, Lancaster J (1995). A probabilistic atlas of the human
  brain: theory and rationale for its development. NeuroImage 2(2):89-101.
  https://doi.org/10.1006/nimg.1995.1012
