# Learn Probability Density Functions using Roll-Number-Parameterized Non-Linear Model  

**Course:** UCS654 - Predictive Analytics using Statistics  
**Assignment:** Assignment-3 (Advanced Mathematics)  
**Name:** Atharva Pandey  
**Roll Number:** 102303372  

---

## About the Project  

This project presents a roll-number-dependent nonlinear transformation approach to estimate the parameters of a probability density function using real-world environmental air quality data.  

The study utilizes **NO₂ (Nitrogen Dioxide)** concentration values from the India Air Quality Dataset and determines the parameters of a Gaussian-type probability density function after applying a nonlinear transformation to the observations.

---

## Objective  

To apply a roll-number-based nonlinear transformation to NO₂ measurements and estimate the parameters $(\lambda, \mu, c)$ of the probability density function:

$$
\hat{p}(z) = c \* e^{-\lambda (z-\mu)^2}
$$

---

## Dataset  

- **Dataset:** India Air Quality Data  
- **Feature Used:** NO₂ concentration  
- **Source:** https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data  

---

## Methodology  

### Step 1 — Non-Linear Transformation  

Each NO₂ observation $(x)$ is transformed into $(z)$ using:

$$
z = x + a_r \sin(b_r x)
$$

where  

$$
a_r = 0.05(r \bmod 7), \qquad 
b_r = 0.3(r \bmod 5 + 1)
$$

For roll number **102303372**

| Parameter | Value |
|-----------|-------|
| $a_r$     | 0.15   |
| $b_r$     | 0.9   |

---

### Step 2 — Parameter Estimation  

| Parameter | Estimated Value |
|------------|-----------------|
| $\mu$      | 25.813602298039363 |
| $\lambda$  | 0.0014599841447783934 |
| $c$        | 0.021557536662488812 |

$$
\lambda = \frac{1}{2\sigma^2}, \qquad
c = \sqrt{\frac{\lambda}{\pi}}
$$

---

## Graphical Analysis  

### Histogram of Original NO₂ Data  

![Histogram of NO2](output1.png)

The histogram demonstrates a positively skewed distribution. Most observations lie within lower concentration ranges, while fewer high-pollution readings create an extended right tail.

---

### Histogram of Transformed Variable with Fitted PDF  

![Histogram of Transformed Data](output2.png)

Following the nonlinear transformation, the distribution becomes smoother. The fitted theoretical probability density curve closely aligns with the central portion of the histogram, indicating that the estimated parameters effectively describe the transformed data.

---

## Final Density Function  

$$
\hat{p}(z) = 0.021557536662488812 \* e^{-0.0014599841447783934 (z - 25.813602298039363)^2}
$$

---

## Conclusion  

The roll-number-parameterized nonlinear transformation successfully generated a modified dataset suitable for probabilistic modeling.  

Statistical estimation techniques were applied to learn the parameters of the probability density function directly from environmental data. The graphical comparison confirms that the fitted model provides a reliable approximation of the transformed NO₂ distribution.
