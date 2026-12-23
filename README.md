# Minimum Wage and Employment in Finance and Insurance

**When a state raises its minimum wage, how does employment in finance and insurance change relative to other states?**

I used Stata to compare employment and minimum wages across U.S. states over time. Finance and insurance offers an interesting test of wage policy because the same industry includes both highly paid specialists and support workers whose wages may be closer to the legal minimum.

## What changed across models?

In the preliminary analysis, states with higher minimum wages tended to have more finance and insurance jobs. The estimated relationship turned negative after accounting for year effects in the model measured in dollars and jobs. The change in sign shows how much the comparison depends on whether the model accounts for trends common to all states.

## Research design

The state panel follows the same states over multiple years. I used state fixed effects to account for persistent differences between states, such as the historical concentration of financial firms. Year fixed effects account for common shocks, such as a nationwide recession.

The log-log specification expresses the relationship in percentage terms.

$$
\ln(Employment_{st}) = \alpha_s + \lambda_t + \beta \ln(MinimumWage_{st}) + \varepsilon_{st}
$$

Here, $s$ identifies the state and $t$ identifies the year. The coefficient $\beta$ estimates the percentage change in sector employment associated with a 1% increase in the minimum wage, after accounting for state and year effects.

| Stata variable | Measure | Sample mean | Observed range |
| --- | --- | ---: | ---: |
| `EmpEnd` | Finance and insurance employment | 120,914 jobs | 6,464–646,119 |
| `mw` | Hourly minimum wage | $7.16 | $1.60–$17.50 |

The logged variables are `lnEmpEnd` and `lnmw`. The coefficient in the original units measures jobs per dollar. The log-log coefficient measures elasticity. The two estimates answer different questions and cannot be compared directly by magnitude.

## What the data can tell us

A decline in total employment could reflect fewer hires, more departures, or both. Aggregate employment counts cannot distinguish those mechanisms or identify which occupations experienced the change. State-specific economic shifts may also affect both wage policy and hiring, so the estimates alone do not establish causation.

A useful extension would compare hiring and separation rates across occupations with different starting wages. That would help test whether changes are concentrated in jobs closest to the wage floor.

---

**Laith Al-Zriqat** · Business Analytics and Economics · Cleveland State University
