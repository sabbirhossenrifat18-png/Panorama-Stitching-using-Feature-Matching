# Panorama Stitching using Feature Matching

CSE438 Digital Image Processing term project: stitching overlapping photos into one panorama with OpenCV.  Team project (3 members).

## Pipeline
1. Feature detection (SIFT or ORB)
2. kNN matching with Lowe's ratio test
3. Homography estimation with RANSAC
4. Warping, feather blending and cropping

## Example run (3 photos)
| Image pair | SIFT good matches | RANSAC inliers |
|---|---|---|
| 1 and 2 | 472 | 231 |
| 2 and 3 | 380 | 163 |

The notebook also compares SIFT with ORB, with and without RANSAC.

## How to run
Open the notebook in Google Colab. Put overlapping photos, named left to right, in a Google Drive folder, set `DRIVE_FOLDER` in Cell 2B, then run Cells 1, 2B, 3 and 4.
