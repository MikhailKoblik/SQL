**COVID-19 Data Exploration in SQL**

**Tools & Techniques**
* Joins, CTEs, Windows Functions, Aggregate Functions, Creating Views, Converting Data Types
**Key Insights**
* In Germany, the case fatality rate among confirmed COVID-19 cases was initially high and volatile, before stabilizing between roughly 1-5%. By early 2022, it declined to below 1%.
* Approximately 45% of Germany’s population has been infected with COVID-19 at least once since the beginning of the pandemic.
* The countries reporting the highest absolute number of COVID-19 deaths are the United States, Brazil, India, Russia, and Mexico.
* When adjusted for population size, the highest COVID-19 death rates were observed in Peru, Bulgaria, North Macedonia, Bosnia and Herzegovina, and Hungary.
* South America exhibits the highest COVID-19 death rate relative to population size, while Europe records the highest absolute number of deaths.
* By the end of 2020, 0.21% of Germany’s population had received at least one vaccine dose. By the end of 2021, the total number of administered vaccine doses nearly equalled twice the size of the German population.
* Countries with higher proportions of fully vaccinated individuals generally experienced lower COVID-19 death rates relative to their population.
* In Germany, fluctuations in the relationship between policy stringency and the COVID-19 reproduction rate suggest that non-pharmaceutical interventions alone do not fully explain changes in transmission dynamics.
* Czechia, Slovenia, Belgium, Bulgaria and Slovakia recorded the highest numbers of ICU patients per million inhabitants.
* Germany reached its highest 7-day rolling average of new COVID-19 cases in late March 2022, with approximately 226984 cases.
* Among the ten countries with the highest COVID-19 death rates relative to the population size, only Peru has a median age below 30. Most of these countries have median ages above 40, and their average GDP per capita is approximately 26,445$. 

**Data Information**
* Dataset downloaded from [docs.owid.io](https://docs.owid.io/projects/etl/api/covid/)

**SQL Query**
--Looking at imported data

SELECT *
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
ORDER BY country, date


SELECT *
FROM PortfolioProject..CovidVaccinations
WHERE continent IS NOT NULL
ORDER BY country, date


--Shows likelihood of dying of COVID-19 if tested positive in a specific country (here Germany)

SELECT country, date, total_cases, total_deaths, (CAST(total_deaths AS FLOAT) / NULLIF(total_cases, 0))	 * 100 AS DeathPercentage
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL AND country = 'Germany'
ORDER BY country, date


--Shows what percentage of the population of a specific country (here Germany) has been infected with COVID-19 at each date

SELECT country, date, population, total_cases, (CAST(total_cases AS FLOAT)/population)*100 AS PercentagePopulationInfected
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL AND country = 'Germany'
ORDER BY country, date


--Shows countries with highest total death count

SELECT country, MAX(total_deaths) AS TotalDeathCountCountry
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
GROUP BY country
ORDER BY TotalDeathCountCountry DESC


--Shows countries with highest death count in percent compared to the population

SELECT country, MAX(CAST(total_deaths AS FLOAT) / population) * 100 AS MaxDeathPercentageCountry
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
GROUP BY country
ORDER BY MaxDeathPercentageCountry DESC


--Shows continents with highest death count in percent compared to the population

SELECT continent, MAX(CAST(total_deaths AS FLOAT) / population) * 100 AS MaxDeathPercentageContinent
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
GROUP BY continent
ORDER BY MaxDeathPercentageContinent DESC


--Shows continents with highest total death count

WITH LatestDeaths AS 
(
	SELECT continent, country, MAX(total_deaths) AS CountryDeaths
	FROM PortfolioProject..CovidDeaths
	WHERE continent IS NOT NULL
	GROUP BY continent, country
)
SELECT continent, SUM(CountryDeaths) AS TotalDeathCountContinent
FROM LatestDeaths
GROUP BY continent
ORDER BY TotalDeathCountContinent DESC


--Shows the cumulative number of new vaccinations per day, and percentage of population that has received at least one COVID-19 vaccine. Stored for possible future usage as a view

CREATE VIEW PopulationVacPerc AS
WITH PopulationVacPercCTE
AS
(
SELECT continent, country, date, population, new_vaccinations, SUM(CONVERT(bigint,new_vaccinations)) OVER (PARTITION BY country ORDER BY date) AS RollingPeopleVaccinated
FROM PortfolioProject..CovidVaccinations
WHERE continent IS NOT NULL
--ORDER BY country, date
)
SELECT continent, country, date, population, new_vaccinations, RollingPeopleVaccinated, (CAST(RollingPeopleVaccinated AS FLOAT)/population)*100 AS PercentagePopulationVaccinated
FROM PopulationVacPerc
WHERE country = 'Germany'


--Creates a view of the join of the tables CovidDeaths and CovidVaccinations

CREATE VIEW CovidCombined AS 
	SELECT d.continent, d.country, d.date, d.population, d.total_cases, d.new_cases, d.total_deaths, d.new_deaths,d.excess_mortality,d.hosp_patients, d.weekly_hosp_admissions, d.icu_patients, d.reproduction_rate, d.stringency_index, v.total_tests, v.new_tests, v.tests_per_case, v.total_vaccinations, v.people_vaccinated, v.people_fully_vaccinated, v.new_vaccinations, v.population_density, v.extreme_poverty, v.diabetes_prevalence, v.handwashing_facilities, v.hospital_beds_per_thousand, v.human_development_index, v.positive_rate, v.gdp_per_capita, v.median_age, v.life_expectancy
	FROM PortfolioProject..CovidDeaths d
	JOIN PortfolioProject..CovidVaccinations v
		ON d.country = v.country
		AND d.date = v.date
	WHERE d.continent IS NOT NULL


--Shows the relationship between number of vaccination and death rates

WITH CountryFinal AS
(
	SELECT country, population, MAX(people_fully_vaccinated) AS FullyVaccinated, MAX(total_deaths) AS TotalDeaths
	FROM CovidCombined
	GROUP BY country, population
)
SELECT country, (CAST(FullyVaccinated AS FLOAT) / population) * 100 AS FullyVaccinatedPercent, (CAST(TotalDeaths AS FLOAT) / population) * 100 AS DeathRatePercent
FROM CountryFinal
ORDER BY FullyVaccinatedPercent DESC


--Shows effect of stringency on the reproduction rate of COVID-19 in a specific country (here Germany)

SELECT country, date, reproduction_rate, stringency_index
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
	AND reproduction_rate IS NOT NULL
	AND stringency_index IS NOT NULL
	AND country = 'Germany'
ORDER BY country, date


--Shows which countries experienced the highest strain on their hospitals

SELECT country, MAX(hosp_patients_per_million) AS MaxHospitalizedPerMillion,	MAX(icu_patients_per_million) AS MaxICUPerMillion
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
	AND hosp_patients_per_million IS NOT NULL
GROUP BY country
ORDER BY MaxICUPerMillion DESC


--Shows the 7 day rolling average of new cases in a specific country (here Germany) 

SELECT country, date, new_cases, AVG(CAST(new_cases AS FLOAT)) OVER (PARTITION BY country ORDER BY date ROWS 6 PRECEDING) AS NewCases7DayAvg
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
	AND country = 'Germany'


--Shows the effect of socioeconomic factors on the death rate for each country

SELECT country, gdp_per_capita, median_age, (CAST(MAX(total_deaths)  AS FLOAT) / population) * 100 AS DeathRatePercent
FROM CovidCombined	 
WHERE continent IS NOT NULL
GROUP BY country, gdp_per_capita, median_age, population
ORDER BY DeathRatePercent DESC
