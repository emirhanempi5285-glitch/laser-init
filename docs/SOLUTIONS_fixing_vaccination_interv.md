import numpy as np
# Assuming the simulation environment provides an AgentManager or similar structure

class VaccinationIntervention:
    """
    Models a vaccination campaign that transitions Susceptible (S) agents 
    to Immune/Recovered (R) state at defined intervals.
    
    This component operates by finding and mutating individual agent states,
    allowing the underlying simulation engine to correctly update aggregate counts.
    """
    def __init__(self, model, start_day: int, rate: float, efficacy: float = 1.0):
        """
        Initializes the vaccination intervention component.

        Args:
            model (Model): The base simulation model instance.
            start_day (int): The day when vaccinations begin.
            rate (float): The proportion of S agents targeted daily (e.g., 0.01 for 1%).
            efficacy (float): Reduction factor representing vaccine efficacy.
        """
        self.model = model
        self.start_day = start_day
        self.rate = rate  # Daily target fraction
        self.efficacy = efficacy

    def apply(self):
        """
        Executes the vaccination logic for the current simulation tick.
        
        Instead of modifying self.model.scenario, this method identifies 
        susceptible agents and updates their individual state attributes.
        """
        if self.model.tick < self.start_day:
            return # Vaccination has not started yet

        # 1. Determine the target population count (based on current S count)
        # We calculate the desired number of vaccinations based on the current scenario count,
        # but only apply a fraction of this amount per day.
        current_s = self.model.scenario.S
        total_to_vaccinate = np.floor(current_s * self.rate).astype(int)
        effective_doses = np.floor(total_to_vaccinate * self.efficacy).astype(int)

        if effective_doses <= 0:
            return # Nothing to vaccinate today

        # --- CRITICAL FIX START ---
        
        # In a real framework, this function would interface with the underlying Agent Manager/API.
        # We simulate finding N susceptible agents that need state modification.
        
        agents_to_vaccinate = self._get_susceptible_agents(effective_doses)

        if len(agents_to_vaccinate) < effective_doses:
            print("Warning: Could only find fewer agents than target.")
            effective_doses = len(agents_to_vaccinate)


        # 2. Mutate Agent States (The Correct Action)
        # We loop through the selected agent identifiers and update their properties.
        for agent_id in agents_to_vaccinate:
             # Assuming 'agent' is an interface object associated with agent_id
            agent = self.model.get_agent(agent_id) 
            
            if agent:
                # Change the individual agent's state property from S to R (or Immune)
                agent.set_state("S", "R") 
                # Alternatively, if states are managed via an attribute:
                # agent.susceptible = False
                # agent.immune = True

        # --- CRITICAL FIX END ---
        
        # NOTE: The simulation engine (the underlying framework) must be responsible
        # for recalculating the aggregate self.model.scenario.S and self.model.scenario.R 
        # after all individual agents have had their state modified.
    
    def _get_susceptible_agents(self, count: int) -> list:
        """
        MOCK METHOD: In a real framework, this function would efficiently query 
        the simulation state to retrieve the unique IDs of 'count' susceptible agents.
        """
        # Placeholder logic for demonstration purposes. Assume agent retrieval happens here.
        print(f"INFO: Identifying {min(count, 10)} unique Susceptible agents.")
        return [f"Agent_{i}" for i in range(min(count, 10))]


# --- Usage Example (Conceptual Integration) ---

def setup_model_with_fix(model):
    """Registers the corrected component onto the model."""
    vaccination = VaccinationIntervention(
        model=model, 
        start_day=365, 
        rate=0.01, 
        efficacy=0.9
    )
    # Adding this component ensures it runs at the right time step.
    model.components.append(vaccination)
