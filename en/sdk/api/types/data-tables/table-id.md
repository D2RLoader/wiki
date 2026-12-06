---
title: DataTables::TableId
description: >-
  Identifies a compiled table in the DataTableService catalog. The plugin
  supplies the ID for each query.
published: true
date: '2026-12-06T23:08:38.041Z'
tags:
  - sdk-generated
editor: markdown
dateCreated: '2026-12-06T23:08:38.041Z'
---

<div class="d2rl-tags"><span>Enum</span><span><span class="d2rl-type">uint32_t</span></span><span>D2RLoader</span><span>Since SDK 0.2.0</span><span>D2RLPlugin/data_tables.h</span></div>

<p>These SDK IDs keep the same values across releases. New releases can add IDs.</p>

<h2>Values</h2>

<table class="d2rl-results"><thead><tr><th>Value</th><th>Number</th><th>Meaning</th></tr></thead><tbody>
<tr><td><span class="d2rl-type">Unknown</span></td><td>0</td><td>Does not identify a table. DataTableService rejects this value.</td></tr>
<tr><td><span class="d2rl-type">PlayerClass</span></td><td>1</td><td>Player class names and codes from PlayerClass.</td></tr>
<tr><td><span class="d2rl-type">BodyLocs</span></td><td>2</td><td>Equipment slot codes from BodyLocs.</td></tr>
<tr><td><span class="d2rl-type">StorePage</span></td><td>3</td><td>Vendor page codes from StorePage.</td></tr>
<tr><td><span class="d2rl-type">ElemTypes</span></td><td>4</td><td>Element codes from ElemTypes.</td></tr>
<tr><td><span class="d2rl-type">HitClass</span></td><td>5</td><td>Hit class codes from HitClass.</td></tr>
<tr><td><span class="d2rl-type">MonMode</span></td><td>6</td><td>Full compiled monster mode rows, including the mode names.</td></tr>
<tr><td><span class="d2rl-type">PlrMode</span></td><td>7</td><td>Player animation modes from PlrMode.</td></tr>
<tr><td><span class="d2rl-type">ActCode</span></td><td>8</td><td>Act codes from ActCode.</td></tr>
<tr><td><span class="d2rl-type">ActInfo</span></td><td>9</td><td>Act settings such as town and starting level from ActInfo.</td></tr>
<tr><td><span class="d2rl-type">SkillCalc</span></td><td>10</td><td>Codes for skill calculations from SkillCalc.</td></tr>
<tr><td><span class="d2rl-type">MissCalc</span></td><td>11</td><td>Codes for missile calculations from MissCalc.</td></tr>
<tr><td><span class="d2rl-type">Skills</span></td><td>12</td><td>Full compiled skill rows. findRowById uses the skill ID stored in each row.</td></tr>
<tr><td><span class="d2rl-type">Events</span></td><td>13</td><td>Event identifiers from Events.</td></tr>
<tr><td><span class="d2rl-type">CompCode</span></td><td>14</td><td>Component codes from CompCode.</td></tr>
<tr><td><span class="d2rl-type">MonAi</span></td><td>15</td><td>Monster AI identifiers from MonAi.</td></tr>
<tr><td><span class="d2rl-type">Properties</span></td><td>16</td><td>Property definitions from Properties.</td></tr>
<tr><td><span class="d2rl-type">PropertyGroups</span></td><td>17</td><td>Groups of property descriptors from PropertyGroups.</td></tr>
<tr><td><span class="d2rl-type">States</span></td><td>18</td><td>Unit state definitions from States.</td></tr>
<tr><td><span class="d2rl-type">Hireling</span></td><td>19</td><td>Hireling definitions, including base stats and growth per level.</td></tr>
<tr><td><span class="d2rl-type">Npc</span></td><td>20</td><td>NPC trade settings, including price multipliers.</td></tr>
<tr><td><span class="d2rl-type">Colors</span></td><td>21</td><td>Color codes from Colors.</td></tr>
<tr><td><span class="d2rl-type">MonStats</span></td><td>22</td><td>Main monster definitions from MonStats.</td></tr>
<tr><td><span class="d2rl-type">MonSounds</span></td><td>23</td><td>Monster sound assignments from MonSounds.</td></tr>
<tr><td><span class="d2rl-type">MonStats2</span></td><td>24</td><td>Secondary monster definitions from MonStats2.</td></tr>
<tr><td><span class="d2rl-type">MonPlace</span></td><td>25</td><td>Monster placement codes from MonPlace.</td></tr>
<tr><td><span class="d2rl-type">MonPreset</span></td><td>26</td><td>Preset monster entries from MonPreset.</td></tr>
<tr><td><span class="d2rl-type">WanderingMon</span></td><td>27</td><td>Monster class entries from WanderingMon.</td></tr>
<tr><td><span class="d2rl-type">SuperUniques</span></td><td>28</td><td>Named super unique monster definitions from SuperUniques.</td></tr>
<tr><td><span class="d2rl-type">Missiles</span></td><td>29</td><td>Projectile definitions from Missiles.</td></tr>
<tr><td><span class="d2rl-type">MonLvl</span></td><td>30</td><td>Monster stat scaling by level from MonLvl.</td></tr>
<tr><td><span class="d2rl-type">MonSeq</span></td><td>31</td><td>Monster animation sequence entries from MonSeq.</td></tr>
<tr><td><span class="d2rl-type">SkillDesc</span></td><td>32</td><td>Skill display settings such as tooltip strings and skill tree positions.</td></tr>
<tr><td><span class="d2rl-type">Overlay</span></td><td>33</td><td>Visual effect overlay definitions from Overlay.</td></tr>
<tr><td><span class="d2rl-type">CharStats</span></td><td>34</td><td>Character class stats such as starting attributes and gains per level.</td></tr>
<tr><td><span class="d2rl-type">ItemStatCost</span></td><td>35</td><td>Stat definitions from ItemStatCost, including save and display settings.</td></tr>
<tr><td><span class="d2rl-type">MonEquip</span></td><td>36</td><td>Monster equipment entries from MonEquip.</td></tr>
<tr><td><span class="d2rl-type">MonPet</span></td><td>37</td><td>Compiled monster pet settings from MonPet.</td></tr>
<tr><td><span class="d2rl-type">PetType</span></td><td>38</td><td>Pet type definitions, including limits and icon settings.</td></tr>
<tr><td><span class="d2rl-type">ItemUiCategories</span></td><td>39</td><td>Item categories for the game interface.</td></tr>
<tr><td><span class="d2rl-type">RunewordUiCategories</span></td><td>40</td><td>Runeword categories for the game interface.</td></tr>
<tr><td><span class="d2rl-type">ItemTypes</span></td><td>41</td><td>Item type definitions. findRowById uses the row index. findRowByCode uses the item type code.</td></tr>
<tr><td><span class="d2rl-type">Sets</span></td><td>42</td><td>Definitions of item sets and their group bonuses.</td></tr>
<tr><td><span class="d2rl-type">SetItems</span></td><td>43</td><td>Definitions of the individual items that belong to sets.</td></tr>
<tr><td><span class="d2rl-type">UniqueItems</span></td><td>44</td><td>Unique item definitions. This is separate from the base item table.</td></tr>
<tr><td><span class="d2rl-type">MonProp</span></td><td>45</td><td>Property assignments for monsters from MonProp.</td></tr>
<tr><td><span class="d2rl-type">MonType</span></td><td>46</td><td>Monster type definitions and their type equivalences.</td></tr>
<tr><td><span class="d2rl-type">MonUMod</span></td><td>47</td><td>Unique monster modifier definitions from MonUMod.</td></tr>
<tr><td><span class="d2rl-type">Levels</span></td><td>48</td><td>Compiled level records from Levels. findRowById compares the level ID of each row.</td></tr>
<tr><td><span class="d2rl-type">LevelGroups</span></td><td>49</td><td>Level group definitions, including parent groups.</td></tr>
<tr><td><span class="d2rl-type">LevelDefs</span></td><td>50</td><td>Level generation settings from Levels, compiled separately from the Levels rows.</td></tr>
<tr><td><span class="d2rl-type">LvlPrest</span></td><td>51</td><td>Preset map definitions from LvlPrest, including their source files.</td></tr>
<tr><td><span class="d2rl-type">Experience</span></td><td>52</td><td>Character experience values by level and class.</td></tr>
<tr><td><span class="d2rl-type">DifficultyLevels</span></td><td>53</td><td>Rules for each difficulty from DifficultyLevels.</td></tr>
<tr><td><span class="d2rl-type">Objects</span></td><td>54</td><td>Map object definitions from Objects.</td></tr>
<tr><td><span class="d2rl-type">ObjGroup</span></td><td>55</td><td>Map object groups with density and probability entries.</td></tr>
<tr><td><span class="d2rl-type">Belts</span></td><td>56</td><td>Belt slot layouts from Belts.</td></tr>
<tr><td><span class="d2rl-type">CubeMain</span></td><td>57</td><td>Horadric Cube recipe definitions from the compiled CubeMain table.</td></tr>
<tr><td><span class="d2rl-type">Inventory</span></td><td>58</td><td>Inventory layouts, including grid dimensions.</td></tr>
<tr><td><span class="d2rl-type">Items</span></td><td>59</td><td>Combined base item rows from Weapons, Armor, and Misc, in that order. findRowById uses the row index. findRowByCode uses the base item code.</td></tr>
<tr><td><span class="d2rl-type">MagicAffixes</span></td><td>60</td><td>Combined affix rows from MagicSuffix, MagicPrefix, and AutoMagic.</td></tr>
<tr><td><span class="d2rl-type">QualityItems</span></td><td>61</td><td>Modifiers for superior items and the kinds of items that can receive them.</td></tr>
<tr><td><span class="d2rl-type">Gems</span></td><td>62</td><td>Socket effects from Gems, including properties for different kinds of equipment.</td></tr>
<tr><td><span class="d2rl-type">Books</span></td><td>63</td><td>Book and scroll settings, including their skill IDs.</td></tr>
<tr><td><span class="d2rl-type">LowQualityItems</span></td><td>64</td><td>Names of low-quality item variants from LowQualityItems.</td></tr>
<tr><td><span class="d2rl-type">ItemRatio</span></td><td>65</td><td>Parameters for rolling item quality, such as the chance to roll a unique item.</td></tr>
<tr><td><span class="d2rl-type">Runes</span></td><td>66</td><td>Runeword recipes from the active Runes table.</td></tr>
<tr><td><span class="d2rl-type">LvlTypes</span></td><td>67</td><td>Level type records with tile file names and an act number.</td></tr>
<tr><td><span class="d2rl-type">LvlWarp</span></td><td>68</td><td>Level transition definitions, including entry and exit positions.</td></tr>
<tr><td><span class="d2rl-type">LvlMaze</span></td><td>69</td><td>Maze generation settings, including room counts and dimensions.</td></tr>
<tr><td><span class="d2rl-type">UniquePrefix</span></td><td>70</td><td>Name entries from the UniquePrefix table.</td></tr>
<tr><td><span class="d2rl-type">UniqueSuffix</span></td><td>71</td><td>Name entries from the UniqueSuffix table.</td></tr>
<tr><td><span class="d2rl-type">UniqueAppellation</span></td><td>72</td><td>Name entries from the separate UniqueAppellation table.</td></tr>
<tr><td><span class="d2rl-type">Shrines</span></td><td>73</td><td>Shrine definitions from Shrines.</td></tr>
<tr><td><span class="d2rl-type">Composit</span></td><td>74</td><td>Names of animation components from Composit.</td></tr>
<tr><td><span class="d2rl-type">ArmType</span></td><td>75</td><td>Names of arm types from ArmType.</td></tr>
<tr><td><span class="d2rl-type">TreasureClasses</span></td><td>76</td><td>Compiled runtime treasure classes from TreasureClassEx, with dynamic item lists. findRowById uses the row index. <span class="d2rl-since">Since SDK 0.3.0</span></td></tr>
</tbody></table>

<h2>Used by</h2>

<ul class="d2rl-uses">
<li><a href="/en/sdk/api/services/data-table/find-row-by-code">DataTableService.findRowByCode</a></li>
<li><a href="/en/sdk/api/services/data-table/find-row-by-id">DataTableService.findRowById</a></li>
<li><a href="/en/sdk/api/services/data-table/get-row">DataTableService.getRow</a></li>
<li><a href="/en/sdk/api/services/data-table/get-table">DataTableService.getTable</a></li>
<li><a href="/en/sdk/api/types/data-tables/row-view">DataTables::RowView</a></li>
<li><a href="/en/sdk/api/types/data-tables/table-view">DataTables::TableView</a></li>
</ul>

<p class="d2rl-up"><a href="/en/sdk/api/types/data-tables">All types of D2RLPlugin/data_tables.h</a></p>

