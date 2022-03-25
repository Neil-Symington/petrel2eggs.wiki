Interpretation uncertainty is quite simply a quantification of our uncertainty about some prediction based on interpreting data. While interpretation uncertainty is often overlooked within earth sciences, it is critically important to consider given how inadequate and noisy our data typically is. Geological modelling involves classifying an unknowably complex environment into discrete units (i.e. stratigraphy) and modelling their geometry based on various data including surface observations, intersections at boreholes, geophysical models and some understanding of geological processes. Here we consider the uncertainty of point or line based interpretations from AEM bulk conductivity models. 

Fundamentally, interpretation is a form of subjective judgement and uncertainties should be quantified based on the interpreters lack of knowledge about the true system. Interpretation uncertainty can be related to either incomplete information (epistemic uncertainty) and system conceptualisation (conceptual uncertainty). Epistemic uncertainty arises due to errors/ biases in the AEM model and simplifying assumptions about the earth that are inherent in all geophysical modelling. System conceptualisation include assumptions about how geology relates to bulk conductivity and the geological framework from which he/ she is working. An interpreter should be aware of both of these and aim to quantify the uncertainty accordingly.


## AEM uncertainty

Airborne electromagnetics (AEM) is a powerful and low-cost tool for imaging the conductivity structure of the near subsurface across large areas. AEM is a mature geophysical technique and is used in a range of fields including mineral exploration, groundwater studies and geological mapping. To produce usable information from our AEM data, we use geophysical inversion to produce bulk conductivity models of the subsurface. At Geoscience Australia, we mostly us GA-LEI, which is part of the open-source GA-AEM software suite (https://github.com/GeoscienceAustralia/ga-aem). This inversion is deterministic and produces a single 'best inversion' based on minimising the data misfit and using regularisation to penalise sharp vertical gradients within the models. Uncertainty in AEM bulk conductivity is considerable and arises from data errors, data bias, poor data fits, conceptual uncertainty relating to assumptions underpinning the inversion procedure and model non-uniqueness, where an infinite set of models can adequately fit the data.

Fortunately considerable work has gone into estimating geophysical model uncertainty. Probabilistic AEM inversion involves generating 10s or 100s of thousands of AEM models that are all equally probable given AEM data, noise estimates and modelling assumptions. The ensemble of AEM models can be interrogated to estimate the posterior distribution of model parameters. From this we are able to understand the range of models that are possible and better understand how this may propagate into interpretation uncertainty.




## Probabilistic inversion

Other significant sources of uncertainty include the quality of the data with respect to the property under investigation, data sparsity, errors introduced during interpolation and extrapolation from spatial datasets and errors in model conception. The salience of the adage that if you ‘ask 50 geologists for the answer you will get 50 different answers’ becomes clear when we understand how poorly constrained most geological modelling problems are and how inadequate the data typically are.


Probabilistic AEM inversion is one approach to quantifying bulk conductivity model uncertainty. This involves using Monte Carlo sampling to invert the AEM data 10s of thousands of times. The ensemble of models can then be queried to understand the distribution of model parameters (known as the posterior) that are possible given the AEM data. This posterior allows us to estimate model uncertainty due to data noise and model non-uniqueness.
