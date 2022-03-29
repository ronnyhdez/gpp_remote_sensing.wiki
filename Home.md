Welcome to the gpp_remote_sensing wiki!

I liked your talk. Good pace, clear narration. Some observations:

• Don’t start with motherhood statements. You are not introducing an hour-long lecture to undergraduate students on global biogeochemical cycles, climate change, and biodiversity. You are introducing your own specialized research to expert peers in 5 minutes. You can safely assume they have heard of photosynthesis. Please feel free to jump right in with a focused rationale and problem statement.

• The eddy covariance is the first slide you need after a focused rationale and problem/objective statement. It’s not clear to me what that instrument does. Is it just one sensor in the picture? Or do you need a series of sensors at different heights to measure gradients and fluxes? Or do you just measure concentrations? Where does eddy covariance come in? I’d appreciate an explanation how this work. (use the time you saved not explaining what photosynthesis does :-)

• I think for the application in the end, you want to say “monitor” not “validate”. It’s a strong ending with a plausible application of your research

 

Website: Website design is great.

 

Title: How about: Validating remotely sensed estimates of gross primary productivity

 

Home page: Good, but for the final version add the missing elements of a complete abstract.

 

Intro/Objectives: That does the job

 

Methods:

• You say “Data is available from the environet data portal”, linked to the home page. This is not helpful. I don’t even know what I’m looking for. Describe the data and it’s identifier in detail and link to the relevant sub-pages. Also, this is git-hub. Can you make the data you analyze directly accessible here as well?

• Same for MODIS data. There are hundreds of MODIS products. Which one exactly are you using and where can I find it? It would be nice to show a local map showing the nature of the data you are using here. Is it smart to use a single pixel? This kind of data is inherently noisy. Could an average of a larger area around your flux tower yield better results? Explain what indices you use and how they work in principle. Why can they serve as proxy for GPP?

• What about climate data? Presumably from flux-tower instruments?

 

Data:  

• Fig 1 does it, you don’t need Fig 2.

• I do not like the color ramp of Fig 3, which does not help me with anything. However, if you use single, contrasting colors to identify years (maybe the overall driest year in yellow to the overall wettest year in dark blue), then it could help me to mentally align Figs 1, 3 … etc. Including the GPP data.

• Every figure needs a caption that has a figure number and fully explained what I see there.

• How does the flux tower infer measure or estimate GPP?

• There is a bug that prevents me from reading the paragraph that starts “We fitted a linear model …”. The paragraph extends beyond the screen to the right. BTW, say “I” not “We”

• What’s “GPP EDA”. None of this was mentioned earlier. How can I remotely sense GPP. That’s more than an index based on spectral bands, and needs to be coved in the methods. Estimates of GPP may possibly make use of climate data. Check this. If true, you need to be careful with your inferences because your analysis potentially becomes circular: you ask how is climate data related to GPP estimates that were derived using climate data as auxiliary predictors in the first place.

 

Results & Discussion:

• OK you have a bit of a missing piece here.

• Given the time constraints, start with some scatter plots of the variables you want to validate.

• You can do ordinations and direct and indirect gradient analyses on how NDVI and EVI indices and GPP estimates relate to climate variables at a monthly time step.

• Acknowledge the limitations: you only have 4 years of data from a single point. There is not much you can develop here that has larger applications. However if you would do it for longer time series from many flux towers, the approach could in principle be used to build better models to estimate GPP.