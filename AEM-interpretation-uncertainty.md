Interpretation uncertainty is quite simply a quantification of our uncertainty about some prediction based on interpreting data. While interpretation uncertainty is often overlooked within earth sciences, it is critically important to consider given how inadequate our data is. Geological modelling involves classifying an unknowably complex environment into discrete units (i.e. stratigraphy) and modelling their geometry based on various data including surface observations, intersections at boreholes, geophysical models and some understanding of geological processes. Here we consider the uncertainty of point or line based stratigraphic interpretation from AEM bulk conductivity models. 

Fundamentally, interpretation is a form of subjective judgement and uncertainties should be quantified based on the interpreters lack of knowledge about the true system. Unlike uncertainty associated with measurement or even geophysical modelling, there is no established method for quantifying this uncertainty.  Interpretation uncertainty can be related to either incomplete information (epistemic uncertainty) and system conceptualisation (conceptual uncertainty). Epistemic uncertainty arises due to errors/ biases in the AEM model and simplifying assumptions about the earth that are inherent in all geophysical modelling. System conceptualisation include assumptions about how geology relates to bulk conductivity and the geological framework from which he/ she is working. An interpreter should be aware of both of these and aim to quantify the uncertainty accordingly.

## AEM uncertainty

Airborne electromagnetics (AEM) is a powerful and low-cost tool for imaging the conductivity structure of the near subsurface across large areas. AEM is a mature geophysical technique and is used in a range of fields including mineral exploration, groundwater studies and geological mapping. To produce usable information from our AEM data, we use geophysical inversion to produce bulk conductivity models of the subsurface. At Geoscience Australia, we mostly us GA-LEI, which is part of the open-source GA-AEM software suite (https://github.com/GeoscienceAustralia/ga-aem). This inversion is deterministic and produces a single 'best inversion' based on minimising the data misfit and using regularisation to penalise sharp vertical gradients within the models. Uncertainty in AEM bulk conductivity is considerable and arises from data errors, data bias, poor data fits, conceptual uncertainty relating to assumptions underpinning the inversion procedure and model non-uniqueness, where an infinite set of models can adequately fit the data.

Fortunately considerable work has gone into estimating geophysical model uncertainty. AEM data noise can be estimated by flying repeat survey lines and high-altitude lines (Green & Lane 2003). Probabilistic AEM inversion involves generating 10s or 100s of thousands of AEM models that are all equally probable given AEM data, the noise estimates and modelling assumptions. The ensemble of AEM models can be interrogated to understand the distribution of model parameters (known as the posterior) that are possible given the AEM data. The posterior allows us to estimate model uncertainty due to data noise and model non-uniqueness and better understand how this may propagate into interpretation uncertainty. One typical approach is to plot the 10th, 50th and 90th percentile conductivity models from the posterior to better understand the distribution of parameters and sub-surface features (see below).

![](https://github.com/Neil-Symington/petrel2eggs/blob/main/images/104501_section.png)

## Conceptual uncertainty

Our natural inclination as geoscientists who are interpreting geoscientific data is to start with a conceptual model about the system we are going to interpret and update this model as more data and information comes in. However, it is now widely accepted that many conceptual models can be explained by the available data and there are many examples of where new data renders existing conceptual models invalid (Bredehoeft 2005). This type of uncertainty is difficult to handle as considering and testing multiple conceptual models takes a lot of work and imagination. There is no ready remedy for this other than gathering as much data as possible and keeping an open mind when interpreting these data.

## Interpretation uncertainty

So how best to handle uncertainty during geological modelling given the range of uncertainty described above? This question cannot be decoupled from the objectives of the model and the 3D modelling approach, which is beyond the scope of the workflow described in this repository. Instead we are interested in capturing interpretations and interpretation uncertainty so it can be stored in a database and used as part of future modelling studies. The limitations of this are that uncertainty needs to be captured by a single value and a text based description, which is particularly limiting where unequally distributed around the interpreted depth.

## Method

In this package I calculate uncertainty for each point using a simple equation. Uncertainty is calculated using the sum of the additive uncertainty and the multiplicative uncertainty.

total_uncertainty = mutliplicative_uncertatinty * depth + additive_uncertainty

The multiplicative component of the uncertainty scales linearly with the depth of the interpretation. This is recognising the loss of resolution with depth. The additive component is depth invariant and dominates the uncertainty for shallower inversions.

The in the multiplicative and additive uncertainty values depends on the conductivity of the overlying material and underlying material as well as data acquisition parameters. In my experience the best approach to choosing appropriate values is through trial and error. My approach is to trial values and plot the uncertainty on a conductivity percentile plot like that shown above. This allows us to assess if the interpreted interface falls within the uncertainty in the 10th, 50th and 90th percentile conductivity models. As described above, there are difficult to quantify uncertainties that can't be handled by probabilistic inversion. My approach for handling this is to be conservative with my estimates of uncertainty.

Finally the code also allows the user to use the AEM layer thickness in the uncertainty equation above. This is marginally more complex to implement but more allows the multiplicative noise to scale with depth in a way that is more appropriate given how we understand AEM signal to attenuate with depth.

A limitation of this approach is that the uncertainty model does not account for variation in the conductance of the overlying material which also attenuates the AEM signal. In terrains with highly variable geology including the conductance in the uncertainty equation might well be worthwhile.


References

Bredehoeft, J. (2005). The conceptualization model problem—surprise. Hydrogeology journal, 13(1), 37-46.
Green, A., & Lane, R. (2003). Estimating noise levels in AEM data. ASEG Extended Abstracts, 2003(2), 1-5.
