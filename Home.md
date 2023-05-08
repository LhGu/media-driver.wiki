# Known Issues
Media-driver may have some known issues as below for feature implementation due to hardware/API limitation or historical reasons.

# Forward and Backward Reference
**Root Cause:** Detail in [PR/1162](https://github.com/intel/media-driver/pull/1162).
In media driver, we treat **pFwdRef** as future frame and uses **pBwdRef** as previous frame for ADI.  
However, in VAAPI, we defines forward_references as past frames and defines backward_references as future frames.  
**Impact:** Our ADI quality may be reduced because of this mistake.  
Most of usages is in our internal tests. The impact of this mistake is under control. It does not impact a lot on our customers.

