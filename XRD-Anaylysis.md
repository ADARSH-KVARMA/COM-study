# PHASE IDENTIFICATION
Here is the completed procedure for determining the phase of a sample using the **Hanawalt Method**.

This method is a systematic search-match technique used to identify crystalline substances based on their diffraction patterns. It relies heavily on the **three strongest peaks** in the diffractogram.

**1) Powder the sample.**
*(Note: Do not powder using high-energy ball milling for extended periods, as this introduces lattice strain or can make the sample amorphous, broadening the peaks and making identification difficult. Use an agate mortar and pestle for gentle grinding.)*

**2) Measure the diffraction pattern.**
*(Obtain the Intensity vs. $2\theta$ plot using an X-ray diffractometer.)*

**3) Calculate the d-spacings ($d$) for all peaks.**
The Hanawalt method relies on interplanar spacing ($d$), not the angle ($2\theta$), because $d$-values are independent of the X-ray wavelength used. Use Bragg’s Law:
$$ \lambda = 2d \sin \theta \implies d = \frac{\lambda}{2 \sin \theta} $$

**4) Determine the Relative Intensities ($I/I_0$).**
*   Identify the peak with the maximum intensity (tallest peak). Assign it a value of **100**.
*   Scale the intensity of all other peaks as a percentage of this strongest peak.
    $$ I_{\text{rel}} = \left( \frac{I_{\text{measured}}}{I_{\text{max}}} \right) \times 100 $$

**5) Identify the "Hanawalt Pairs" (The 3 Strongest Lines).**
List the $d$-spacings of the three strongest peaks in descending order of intensity:
*   $d_1$: The $d$-spacing of the strongest peak (Intensity = 100).
*   $d_2$: The $d$-spacing of the second strongest peak.
*   $d_3$: The $d$-spacing of the third strongest peak.

**6) Search the Hanawalt Groups.**
Open the **Hanawalt Search Manual** (or the ICDD/JCPDS database). The manual is divided into groups based on the $d$-spacing of the strongest line ($d_1$).
*   Locate the group range that contains your experimental $d_1$ value. (e.g., if your $d_1$ is 2.85 Å, look in the group 2.80–2.89 Å).

**7) Match the Second Strongest Line ($d_2$).**
Within that $d_1$ group, look down the column to find a match for your second strongest line ($d_2$). The manual lists entries sorted by $d_2$ within each $d_1$ group. Allow for a small margin of error (typically $\pm 0.01$ to $0.02$ Å).

**8) Verify with the Third Line ($d_3$).**
Once you find a potential match for $d_1$ and $d_2$, check if the third strongest line ($d_3$) listed in the manual matches your experimental $d_3$.

**9) Confirm with the Standard Card (JCPDS/ICDD Card).**
If the top three lines match, retrieve the full standard data card (PDF - Powder Diffraction File) for that candidate phase.
*   Compare **all** remaining peaks in your experimental pattern with the peaks listed on the standard card.
*   All peaks in the standard card must be present in your sample (unless they are too weak to be seen).
*   The relative intensities should roughly match.

**10) Check for Residual Peaks (Multi-phase Analysis).**
If all the peaks of the identified phase are accounted for, but there are still "leftover" peaks in your experimental pattern:
*   The sample is a mixture.
*   Ignore the peaks belonging to the first identified phase.
*   Rescale the intensities of the *remaining* peaks (set the tallest remaining peak to 100).
*   Repeat steps 5 through 9 for these remaining peaks to identify the second phase.
---






# Crystallite Size Determination and Lattice Strain Analysis

### **Purpose: Calculation of Crystallite Size (Grain Size)**


### **Complete Procedure**

**1) Remove $K_\beta$ Radiation**
* **Why:** The X-ray source emits both $K_\alpha$ (strong) and $K_\beta$ (weak) radiation. $K_\beta$ creates "ghost peaks" that can distort the shape of the main diffraction peaks.
* **How:** This is done using a physical filter (e.g., Nickel filter for Copper sources) during measurement, or by using software (like HighScore Plus or Jade) to mathematically strip the $K_\beta$ component from the raw data.

**2) Find the FWHM (Full Width at Half Maximum)**
* **How:** Fit the peak using a mathematical profile (Gaussian, Lorentzian, or Pseudo-Voigt) in your analysis software.
* **Result:** This gives you **$B_{obs}$** (Observed Broadening) in degrees.



**3) Measure Instrumental Broadening ($B_{inst}$)**
* **Why:** The diffractometer itself (slits, detector geometry, beam width) adds artificial blur to the peaks. We must subtract this to find the broadening caused *only* by the sample.
* **How:** Run a Standard Reference Material (SRM) like Silicon or Lanthanum Hexaboride (LaB$_6$) that has large, stress-free crystals. Measure the FWHM of its peaks. This value is **$B_{inst}$**.

**4) Calculate the "Pure" Broadening ($\beta$)**
* Subtract the instrumental broadening ($B_{inst}$) from the observed sample broadening ($B_{obs}$).
* **Formulas:**
    * *If peak profiles are Gaussian:*
        $$\beta^2 = B_{obs}^2 - B_{inst}^2$$
    * *If peak profiles are Lorentzian:*
        $$\beta = B_{obs} - B_{inst}$$
    * *(Note: Most modern software handles this automatically via geometric convolution if an instrument standard file is loaded).*

**5) Convert $\beta$ to Radians**
* **Crucial Step:** The physical equations do not function with degrees. You must convert the angle.
* **Formula:**
    $$\beta_{rad} = \beta_{deg} \times \left( \frac{\pi}{180} \right)$$

**6) Identify the Bragg Angle ($\theta$)**
* Note the $2\theta$ position of the peak you are analyzing and divide it by 2 to get $\theta$.

**7) Apply the Scherrer Equation**
* Calculate the average crystallite size ($D$).
    $$D = \frac{K \lambda}{\beta \cos \theta}$$
* **Where:**
    * **$D$:** Crystallite size (usually in nm).
    * **$K$:** Shape factor (typically **0.9** for spherical particles).
    * **$\lambda$:** X-ray wavelength (e.g., **0.15406 nm** for Cu-K$\alpha$).
    * **$\beta$:** Pure broadening in **radians** (from Step 5).
    * **$\theta$:** Bragg angle (from Step 6).

**8) (Advanced) Check for Lattice Strain (Williamson-Hall Plot)**
* If the crystallite size varies significantly between different peaks (e.g., the calculated size at 30° is very different from 60°), the broadening is likely a combination of size *and* lattice strain.
* To separate these, use the **Williamson-Hall equation**, which fits the form of a linear equation ($y = mx + c$):
    $$\beta \cos\theta = 4\varepsilon \sin\theta + \frac{K\lambda}{D}$$
* **The Plot:**
    * **X-axis:** $4 \sin\theta$
    * **Y-axis:** $\beta \cos\theta$
    * **Slope ($m$):** Strain ($\varepsilon$)
    * **Y-intercept ($c$):** Size component ($\frac{K\lambda}{D}$)



---
