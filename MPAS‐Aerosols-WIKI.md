Welcome to the MPAS-Model wiki!

Here you will find information on how to compile, build an experiment, and run a forecast with the MPAS model.

The model has the capability to simulate tracers from a range of sources.


**Pollen Emissions**

**Sea Salt Emissions**

**Dust Emissions**

**Anthropogenic Emissions**

**BB emissions preprocessing and forecasting** 

*Proposed Plan for Emissions Scaling:*
Similar to Kaiser et al. (2012), where the combustion factor β is derived by performing a linear regression between satellite-derived Fire Radiative Power (FRP) and dry matter combustion rates from the Global Fire Emissions Database (GFED), we propose deriving similar relationships using FRP and dry matter combustion rates from your BlueSky outputs, as produced in the ARL experiments (initially over CONUS). If satellite hotspot data (e.g., MODIS, VIIRS) is available, this approach could be extended to Canada.

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-01b21dbb-7fff-1c5e-8932-ca6337ef62fb"><h1 dir="ltr" style="line-height:1.2;margin-left: -0.75pt;margin-top:24pt;margin-bottom:0pt;"><span style="font-size:16pt;font-family:Roboto,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> Available Aerosol tracers&nbsp;</span></h1><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Name | Notes
-- | --
unspec_fine | Fine anthropogenic aerosols, properties of dust, PM2.5.
unspc_coaarse | Coarse anthropogenic aerosols, properties of dust, PM10
smoke_fine | Fine smoke aerosol, PM2.5
smoke_coarse | Coarse smoke aerosol, PM10
dust_fine | Fine (natural) dust aerosol, PM2.5
dust_coarse | Coarse (natural) dust aerosol, PM2.5
polp_all | Bulk coarse pollen, PM100
polp_tree | Coarse tree pollen, PM100
polp_grass | Coarse grass pollen, PM100
polp_weed | Coarse weed pollen, PM100
pols_all | Bulk ruptured pollen, PM2.5
pols_tree | Ruptured tree pollen, PM2.5
pols_grass | Ruptured grass pollen, PM2.5
pols_weed | Ruptured weed pollen, PM2.5
ssalt_fine | Fine sea salt, PM2.5
ssalt_coarse | Coarse sea salt, PM10
vash_fine | Fine volcanic ash, PM2.5
vash_coarse | Coarse volcanic ash, PM10
so4_a_fine | Fine sulfate aerosol, PM2.5
no3_a_fine | Fine nitrate aerosol, PM2.5
nh4_a_fine | Fine ammonium aerosol, PM2.5
mold_fine | Bulk mold spore, PM2.5
bact_fine | Bulk bacteria, PM2.5
plastic_fine | Bulk microplastic, PM2.5

</div></b>

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-47c7e105-7fff-5923-7561-1615c0b2c95a"><h1 dir="ltr" style="line-height:1.2;margin-top:24pt;margin-bottom:0pt;"><span style="font-size:16pt;font-family:Roboto,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Packages/Mechanism/Namelist combinations</span></h1><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Package/Mechanism | Tracers | Namelist
-- | -- | --
mpas_smoke_in | Smoke_fine, smoke_coarse | Conifg_smoke_scheme = ‘on’
mpas_anthro_in | Smoke_fine, smoke_coarse, dust_fine, dust_coarse, unspc_fine, unspc_coarse | Config_anthro_scheme = ‘on’
simple_pollen | Polp_all, pols_all | config_pollen_scheme = ‘simple’
speciated_pollen_primary | Polp_tree, polp_grass, polp_weed, pols_all | config_pollen_scheme = ‘speciated_primary_only”
speciated_pollen_rupture | Polp_tree, polp_grass, polp_weed, pols_tree, pols_grass, pols_weed | config_pollen_scheme = ‘speciated’
mpas_dust_in | Dust_fine, dust_coarse | Config_dust_scheme = ‘on’
mpas_ssalt_in | Ssalt_fine, ssalt_coarse | Config_ssalt_scheme = ‘on’
mpas_volc_in | Vash_fine, vash_coarse | NOT AVAILABLE
mpas_bact_in | bact_fine | NOT AVAILABLE
mpas_mold_in | mold_fine | NOT AVAILABLE
mpas_plastic_in | plastic_fine | NOT AVAILABLE
mpas_sna_in | No3_a_fine, so4_a_fine, nh4_a_fine, nh3, so2 | NOT AVAILABLE
mpas_dms_in | dms | NOT AVAILABLE
mpas_aerosols_in | ?? | ??
  |   |  

</div></b>
