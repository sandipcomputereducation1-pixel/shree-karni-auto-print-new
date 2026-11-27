# Shree Karni Auto Print

Initial frontend for Shree Karni Auto Print.

## Deploy on Render
Create a Render **Static Site** connected to this repository.
- Build Command: leave blank
- Publish Directory: `.`

## Current features
- Upload separate Front and Back images
- Upload one combined image and split it into left/right halves
- Preview and choose A4, 4x6, ID Card Sheet, PVC
- Select copies and print using the browser

## Important
This is the first working frontend step. The combined-image split currently divides the image at its midpoint; it is not yet AI detection. Advanced automatic card detection, perspective correction, crop handles, PDF tools, and backend/admin functions should be added and tested in later steps. Images are processed locally in the browser.
