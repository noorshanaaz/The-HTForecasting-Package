# The-HT-Forecasting-package

	Volatility modelling and forecasting play a critical role in decision-making since they are often associated with turbulence, implying that a high level of risk is associated with the data. Empirical findings have shown that volatility negatively impacts economic stability, and as a result, during periods of instability, volatility clusters, and jumps are created. One consequence of volatility clusters and due to the leverage effect, financial returns usually follow a non-normal distribution with the presence of fat tails. We present the  \texttt{HTforecasting} package for modelling and forecasting data with fat-tailed distributions. The interface allows user-friendly recourse to technical algorithms, supported by the Mathematica \textsuperscript{\tiny\textregistered} framework. In particular, easy access to seasonal time series methods, nonparametric methods, and GARCH models with over 13 different error distributions is offered. The package also allows analysis of user data and based on the data distribution,  an appropriate set of models is suggested to the user. # Package Installation

Mathematica\textsuperscript{\tiny\textregistered} \texttt{version 14.0} was employed for creating the \texttt{HTforecasting} package. The installation process for the package is as follows:\newline
Open the \texttt{HTforecasting.m} file $\rightarrow$ navigate to \texttt{file} $\rightarrow$ from the drop-down menu, select \texttt{Install} and from \texttt{Type of Item to Install}, choose \texttt{package}  $\rightarrow$ click on \texttt{source} $\rightarrow$ select \texttt{From File} $\rightarrow$ choose the package  file $\rightarrow$ click the \texttt{Open} button.
A copy of the package will be created by the Mathematica\textsuperscript{\tiny\textregistered} installer, either in the \texttt{User Base Directory} or the \texttt{Base Directory}. The package can now be loaded, and to overview the inbuilt functions, the user is requested to run \texttt{?HTForecastingApproaches`*} as shown in Fig. \ref{Fig2}.

# The package can now be loaded using either one of the following commands:
– <<HTForecasting‘
– Get["HTForecasting‘"]
– Needs["HTForecasting‘"]
