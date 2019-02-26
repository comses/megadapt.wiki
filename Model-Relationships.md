Component Relationships
-----

### Update Scarcity Model

#### Inputs

- water_scarcity_model
  - study_data
    - CRITICO
    - antiguedad_Ab
    - V_SAGUA

#### Outputs

- study_data
  - NOWater_twoweeks
  - NOWater_week_pois
  - days_wn_water_month
  - days_wn_water_year

### Update Climate Model

#### Inputs

- climate_data
  - year
  - prec
  - runoff

#### Outputs

- study_data
  - f_prec_v
  - f_esc

### Update Ponding

#### Inputs

- ponding_models
  - study_data
    - f_prec_v
    - f_esc
    - n_tramos
    - q100
    - bombeo_tot
    - rejillas

#### Outputs

- study_data
  - encharca

### Determine Site Suitability

#### Inputs

- value_function_config
  - sewer_age
  - shortage_age
  - shortage_failures
  - hydraulic_pressure_failure
  - subsidence

- study_data
  - antiguedad_Ab
  - antiguedad_D
  - q100
  - V_SAGUA
  - falta_dren
  - falta_in
  - days_wn_water_year
  - encharca
  - social pressure
  - PR_2008
  - escurri
  - BASURA
  - subsidenci
  - pres_hid
  - AGEB_ID
  - gasto
  - abastecimi
  - pet_del_dr
  - pet_usr_d
  - PRES_MED
  - crec_rb
  - cal_agua
  - ENF_14
  - NOWater_twoweeks
  - desv_agua
  - desp_agua
  - days_wn_water_month
  - pop_growth
  - FUGAS

#### Outputs

- site_suitability
  - distance_ideal_A1_D
  - distance_ideal_A2_D
  - distance_ideal_A1_Ab
  - distance_ideal_A2_Ab
  - distance_ideal_protest
  - distance_ideal_House_mod_lluvia
  - distance_ideal_House_mod_agua

### Determine Site Selection (SACMCX)

#### Inputs

- site_suitability
  - distance_ideal_A1_D
  - distance_ideal_A2_D
  - distance_ideal_A1_Ab
  - distance_ideal_A2_Ab

#### Outputs

- site_selection
  - A1
  - A2
  - A3
  - A4

### Take Actions (SACMCX)

#### Inputs

- study_data
  - antiguedad_D
  - q100
  - Interventions_D
  - falta_dren
  - bombeo_tot
  - antiguedad_Ab
  - Interventions_Ab
  - V_SAGUA
- site_selection
  - A1
  - A2
  - A3
  - A4
- params
  - maintenance_effectiveness_rate
  - new_infrastructure_effectiveness_rate

#### Outputs

- study_data
  - antiguedad_D
  - q100
  - Interventions_D
  - falta_dren
  - bombeo_tot
  - antiguedad_Ab
  - Interventions_Ab
  - V_SAGUA

### Take Actions (Residents)

#### Inputs

- site_suitability
  - distance_ideal_House_mod_lluvia
  - distance_ideal_House_mod_agua
  - distance_ideal_protest

#### Outputs

- resident_actions
  - agebs_que_protestan
  - HM_LL
  - HM_Agua

### Update Protests

#### Inputs

- n_weeks_in_year
- study_data
- resident_actions
  - agebs_que_protestan

#### Outputs

- study_data
  - protesta
  - social_pressure


### Update Adaptation and Sensitivity

#### Inputs

- study_data
  - house_modifications_D
  - house_modifications_Ab
  - days_wn_water_year
  - ingreso
  - encharca
- resident_actions
  - HM_LL
  - HM_Agua
- params
  - half_sensitivity_d
  - half_sensitivity_Ab

#### Outputs

- study_data
  - house_modifications_D
  - sensitivity_D
  - house_modifications_Ab
  - sensitivity_Ab
  - vulnerability_Ab
  - vulnerability_D

### Update Infrastructure Age

#### Inputs

- params
  - infrastructure decay rate
- study_data
  - antiguedad_D
  - antiguedad_Ab
  - capac_w
  - FALTA_IN
  - pop_growth
  - falta_dren

#### Outputs

- study_data
  - antiguedad_D
  - antiguedad_Ab
  - capac_w
  - FALTA_IN
  - falta_dren