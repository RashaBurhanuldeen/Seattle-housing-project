The primary objective of this project was to evaluate whether an AI Analyst Agent, when provided with appropriate analytical tools and data, could generate useful and reliable insights from a relatively small dataset.

Rather than selecting a large dataset designed to provide comprehensive market coverage, I intentionally chose a comparatively limited Seattle housing dataset to test the AI system's ability to recognize the boundaries of its available evidence. The goal was not only to determine whether the Analyst could identify patterns, but also whether it would appropriately account for limitations such as sample size, missing information, uneven representation, and the absence of important contextual variables.

To evaluate the reliability of the AI-generated insights, a separate Critic Agent was developed to review the Analyst's conclusions, identify unsupported assumptions, distinguish correlation from causation, and highlight situations where the available data was insufficient to support a stronger conclusion.

The project therefore combines traditional data analysis, visualization, AI-assisted interpretation, and critical evaluation. Python was used to establish the underlying evidence, while the Analyst and Critic Agents were used to determine whether that evidence could be translated into meaningful insights without overstating what the dataset could support.

Another key objective was to determine whether the AI would recognize the limitations of the dataset rather than simply generalize from the patterns it observed.
