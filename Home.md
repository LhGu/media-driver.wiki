# Known Issues
Media-driver may have some known issues as below for feature implementation due to hardware/API limitation or historical reasons.

# Forward and Backward Reference
Detail in [PR/1162](https://github.com/intel/media-driver/pull/1162).
In media driver, we treat **pFwdRef** as future frame and uses **pBwdRef** as previous frame for ADI.
However, in our VAAPI, we defines forward_references as past frames and defines backward_references as future frames.