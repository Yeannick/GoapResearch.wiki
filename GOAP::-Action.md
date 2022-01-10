
Action is a class in the GOAP namespace.

**_FUNCTIONS :_**

**`Action()`** :
is the default constructor , with this only **m_Cost** will be initialized with a value of 0.

**`Action(std::string name , int cost)`** :
constructor in which **m_Name** and **m_Cost** will be initialized with the given values

**`bool CanOperateWorldState(const GOAP::WorldState& worldstate) const;`** : 
boolean function // can this Action Operate on the given WorldState ,return true if this worldstate meets the preconditions

**`Action::ActOnWorldState(const GOAP::WorldState& ws) const;`** : 
Act on the given worldstate. Will not check for "eligiblity"  returns a copy worldstate, with effects applied

**`void SetPrecondition(const int key , const bool value)`** : 
Sets a precondition at **Key** with the given **value**

**`void SetEffect(const int key, const bool value)`** : 
Sets an effect at **Key** with the given **value**

**`GetCost()`** : Getter for m_Cost

**`GetName()`** : Getter for m_Name

---------------------------------------------------------------------------------------------------------------------------------------------------------

**_MEMBER VARIABLES_**

**PRIVATE**

`std::string m_Name` : name of the Action

`int m_Cost` : cost of the Action

`std::unordered_map<int,bool> m_PreCondition` : container of the Preconditions

`std::unordered_map<int,bool> m_Effects` : container of the effects

**PUBLIC**

none

