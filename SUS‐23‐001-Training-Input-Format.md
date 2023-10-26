Our inputs are created by applying our baseline event selection and storing passing events within a number of TTree objects. Note that the inputs used for our final training versions are only a subset of the variables contained in these trees.

The inputs are separated into three channels to reflect our three search regions and are labeled 0l, 1l, and 2l. For the MLG paper, we are only showing trainings for on the SYY signal model using the 1l channel as it has the best training statistics.

Additionally, there are a number of systematically varied samples contained within the training root files. These are stored as separate trees with a suffix describing which variation is applied (i.e. JECup, JECdown, JERup, JERdown). These inputs are also used while training. So, the full set of inputs for the MLG paper trainings are:

```myMiniTree_1l, myMiniTree_1lJECdown, myMiniTree_1lJECup, myMiniTree_1lJERdown, myMiniTree_1lJERup```

The list of input variables used in these trainings are given below:

```"Jet_pt_1", "Jet_pt_2", "Jet_pt_3", "Jet_pt_4", "Jet_pt_5", "Jet_eta_1", "Jet_eta_2", "Jet_eta_3", "Jet_eta_4", "Jet_eta_5", "Jet_phi_2", "Jet_phi_3", "Jet_phi_4", "Jet_phi_5", "combined6thToLastJet_pt_cm", "combined6thToLastJet_eta_cm", "combined6thToLastJet_m_cm", "combined6thToLastJet_phi_cm", "Jet_flavb_1", "Jet_flavb_2", "Jet_flavb_3", "Jet_flavb_4", "Jet_flavb_5", "Jet_flavuds_1", "Jet_flavuds_2", "Jet_flavuds_3", "Jet_flavuds_4", "Jet_flavuds_5", "Jet_flavq_1", "Jet_flavq_2", "Jet_flavq_3", "Jet_flavq_4", "Jet_flavq_5", "Jet_flavg_1", "Jet_flavg_2", "Jet_flavg_3", "Jet_flavg_4", "Jet_flavg_5", "Jet_flavc_1", "Jet_flavc_2", "Jet_flavc_3", "Jet_flavc_4", "Jet_flavc_5", "GoodLeptons_pt_1", "GoodLeptons_eta_1", "GoodLeptons_phi_1", "GoodLeptons_m_1", "GoodLeptons_pt_2", "GoodLeptons_eta_2", "GoodLeptons_phi_2", "GoodLeptons_m_2", "fwm2_top6", "fwm3_top6", "fwm4_top6", "fwm5_top6", "jmt_ev0_top6", "jmt_ev1_top6", "jmt_ev2_top6", "Stop1_mass_cm_OldSeed", "Stop1_pt_cm_OldSeed", "Stop1_phi_cm_OldSeed", "Stop1_eta_cm_OldSeed", "Stop2_mass_cm_OldSeed", "Stop2_pt_cm_OldSeed", "Stop2_phi_cm_OldSeed", "Stop2_eta_cm_OldSeed"```

There are a few caveats that need to be taken into account to match our training:
* Due to data/MC disagreement for jet pT and HT, we have decided to "divide out" the problem by using Jet n pt/HT as an input variable instead of Jet n pt as it is calculated in the inputs. So, you will need to divide each jet pt by HT when constructing the inputs for training
* We take the log of jet mass and reconstructed stop mass (Stop1_mass and Stop2_mass) before training in an attempt to normalize relative scales of inputs
