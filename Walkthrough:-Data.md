* `lymph.nii.gz`
* [R.acsv](walkthrough/volume_cropping/R.acsv): Region of interest (ROI) file for the pelvis in `lymph.nii.gz`
  * Created and used in [[volume cropping|Walkthrough:-Volume-Cropping]]
* [pelvis.nii.gz](https://raw.githubusercontent.com/wiki/rg2/jhmr-v2/walkthrough/volume_cropping/pelvis.nii.gz): Cropped version of `lymph.nii.gz` about the pelvis using [R.acsv](walkthrough/volume_cropping/R.acsv).
  * Created in [[volume cropping|Walkthrough:-Volume-Cropping]]
  * Used in [[bone segmentation|Walkthrough:-Bone-Segmentation]], [[mesh creation|Walkthrough:-Mesh-Creation]]
* [pelvis_seg.nii.gz](https://raw.githubusercontent.com/wiki/rg2/jhmr-v2/walkthrough/bone_segmentation/pelvis_seg.nii.gz): Bone segmentation of `pelvis.nii.gz`.
  * Created in [[bone segmentation|Walkthrough:-Bone-Segmentation]]
  * Used in [[mesh creation|Walkthrough:-Mesh-Creation]], [[pao planning and fragment creation|Walkthrough:-PAO-Planning]]
* [pelvis_thresh_sur.ply](https://raw.githubusercontent.com/wiki/rg2/jhmr-v2/walkthrough/mesh_creation/pelvis_thresh_sur.ply): Surface mesh created from basic HU thresholding
  * Created in [[mesh creation|Walkthrough:-Mesh-Creation]]
* [pelvis_sur.ply](https://raw.githubusercontent.com/wiki/rg2/jhmr-v2/walkthrough/mesh_creation/pelvis_sur.ply): Surface mesh of the pelvis created using `pelvis_seg.nii.gz `
  * Created in [[mesh creation|Walkthrough:-Mesh-Creation]]