Welcome to the IrysRunAnalysis wiki!

This Irys run was run with Herpes simplex virus -1 (HSV-1) DNA (red channel) and MBSEC sequence that was inserted to the HSV-1 (attaches green fluorophore). If a spontaneous duplication has occurred we will detect red DNA with more than 1 green square on it. 
This pipeline receives as input folders with tiff Scans (1140 pictures with green channel and 1140 slices with red channel). 
It detects the red line DNA in each picture and the MSBSEC sequence (green squares). It counts the amount of green on the red lines and outputs a summary table. The pipeline stages
1. **Macro_FindEdges_green_correct.ijm** (1-4): For each folder and each stack:
2. convert stack to hyper stack of two channels and 1140 slices.  
3. Separate the green and red channels 
4. For each channel separately :
   A. Run Find Edges in imageJ.
   B. Run Sharpen
   C. Run Smooth
   D. Set intensity threshold 40-255 for the red channel and 0- 509 for the greens 
   E. Run Analyze particles (outputs Masks to tiff) when and save to a matrix file with intensities. 
4. For the red channel: Remove adjacent lines  **New_removeAdjLines_from_tiff.py**. If the overlapping DNA molecules are more than 7 adjacent 255 in a row ->  removed. If more than 20 adjacent it means, there is a leap in the fluorophore and this picture is ignored. Save the results to a new file as a pixel matrix (512*512). 
5. Detect red lines (DNA): **New_detectLines_fromtiff.py** 
6. Detect greens squares (MBSEC sequence): **New_detectgGreen_fromtiff.py**
7. Detect the lines with greens on them **intersectRedGreen_f.R**

