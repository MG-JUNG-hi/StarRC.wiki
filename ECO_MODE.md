# Description about  CMD of StarRC

## ECO_MODE
GPD : <file_new_name> \
ECO_MODE : YES 


### History
StarRC extraction에서 SMC (simultaneous Multi Corner) 로 진행했음에도 불구하고, runtime이 4hour 이었음. \
ECO iteration을 늘리기 위해 Extraction하는 시간을 줄여야 했음. \
그러다 찾은 option이 ECO_MODE임. \
ECO_MODE는 너무 많은 net들이 change되면 Fullchip_extraction 함. \
따라서, 초반의 ECO 때는 ECO flow로 할 필요는 없어 보이고, 이후 ECO 할 대상이 많이 없으면 ECO flow로 하여 runtime을 최소화 하는 방향이 좋아 보임.

### FLOW
```mermaid
flowchart TD
    A[Full chip Extraction] -->|ECO_MODE : YES; GPD: '<'block_name'>'.gpd| B(GPD file 내 inc dir가 생겼는지 확인.)
    B --> |ECO 진행 version 1| C(GPD: Full chip Extraction으로 진행된 gpd_file_name 넣기; ECO_MODE: YES)
    C --> |inc0과 inc 가 유무 확인| D[NETLIST_INCREMENTAL: NO 일 경우, spef file fully extraction 가능.]
    D --> |ECO 진행 version 2| E[ECO_ver1과 동일하게 GPD내 inc 확인 필요. inc0 inc1 inc 가 존재하게 됨.]

```
### 유의 사항
1. ECO flow 진행 시 확인해야 될 사항.
   - SPF netlist는 적용되지 않음.
   - Field Solver extraction 적용되지 않음.
   - Extraction : RC 만 가능.
      - RC : Default로, parasitic resistor와 cap 모두 extract함. nxtgrd file 을 가지고 근사치로 계산됨. (pattern based) \
         nxtgrd 는 공정의 물리적 특성(Cap, Res 등)을 담고 있는 data file이고, 이 file은 grdgenxo tool에 내장된 Field Solver를 통해서 생성됨.

      - FSCOMPARE : Field Solver로 계산한 cap과 EXTRACTION 방식이 pattern based로 나온 결과를 비교하여 둘 사이의 accuracy 차이를 report 해줌. \
         Field Solver는 라플라스 방정식(3D 전기장) 을 통해서 cap 값을 정확하게 계산해주는 것. 속도와 CPU 소모가 큼.
   - Power net extraction 적용되지 않음.
   - COUPLE_TO_GROUND : NO 만 가능.
       - YES: 모든 coupling cap을 ground와 접지하고, scaling factor를 적용
       - NO: coupling cap이 threshold setting에 충족되면 유지.

2. ECO version up이 되면, GPD File name은 그 이전 version의 GPD file 이 필요하고, GPD file 내 README.eco를 확인. \
만약 ORG def 가 궁금하다면, GPD 내 inc0에 incrFullInfo file을 보면 확인 할 수 있음.
3. NETLIST_INCREMENTAL: YES라고 한다면, 하단의 Warning인 SX-3591 와 SX-1093 등을 확인할 수 있음. spef file은 나오지 않기 때문에 (gpd 및 star dir에서도 차이가 없음) NO로 하고 fully extraction하는 게 좋음.

### NEED to check Message
* Performing full extraction with ECO_MODE because prior extraction data not present. (SX-3118)
   - GPD file 내 inc가 없거나, DIR 내 GPD가 없는 경우.

* No logical or physical changes detected.  Skipping extraction and netlisting. (SX-3107)
   - 변경사항이 없다면 해당 message.

* INFORMATION: Found '0.004246' percent ECO net change for this iteration and totally '0.004246' percent ECO net change accumulated since last full chip extraction.  Performing incremental extraction. (SX-3591) \
WARNING: Failed to rename '.TMP.gz' to '../AURORA_TX_Cmax_125c_eco_v3.spef.gz': No such file or directory, will attempt to copy file. (SX-1093) \
WARNING: Unable to open file '.TMP.gz' for reading, error status 'No such file or directory' (SX-1033) \
WARNING: Failed to copy '.TMP.gz' to '../AURORA_TX_Cmax_125c_eco_v3.spef.gz' (SX-1094) \
   - Netlist를 ECO1 version을 copy하고, GPD도 copy하여 ECO2 version에서 NETLIST_INCREMENTAL: YES 로 진행 시 나온 결과. (netlist_file_name 동일, GPD file name 동일)
   - copy했던 spef file은 사라지고, gpd file 및 STAR dir 내 추가된 dir나 file은 없음.
   -  NETLIST_FILE name을 다르게 하여 진행해도 동일한 WARNING이 뜸.

### TEST Case 
#### origin def와 ECO 01 과 ECO 02에 대해 변경된 net에 대해서 차이
CDM > StarXtract -compare_parasitics $RC_file $ref_RC_file -ccap $ccap -tcap $tcap -res $res

변경된 net들에 의해서 일부 net들 또한 tcap이 변경된 것을 확인할 수 있음. (차이는 max 9% 정도) \
해당 diff된 정도는 변경된 net으로 부터 멀어질 수록 수치는 감소함.

Case 1) Orgin DEF (no ECO version) : ECO01 DEF -> spef file 비교 \
**ECO된 net name** : n188 \
**Diff TCAP** : 23.854            6.740          **253.907%** 차이. \
**Path** : /PROJECT_06_PI/1_LAB/PI2/3_MGJUNG/STAR/STAR_ECO_V2/STAR_AURORA_TX_DIFF_eco/org_eco01/tcap.rpt

Case 2) ECO01 DEF : ECO02 DEF -> spef file 비교 \
**ECO된 net name** : u_CORE_TOP/u03_BLK_AHD/u001_AHDVE/u008_FAULT_ENC_top/u002_timing_generator/n6221 \
**Diff TCAP** : 0.533              0.112         **375.072%** 차이. \
**Path** : /PROJECT_06_PI/1_LAB/PI2/3_MGJUNG/STAR/STAR_ECO_V2/STAR_AURORA_TX_DIFF_eco/eco1_eco2/tcap.rpt

Case 3) ECO02 DEF : ECO02 DEF -> spef file 비교, eco02 version DEF를 가지고, ECO flow와 full chip extraction flow로 진행한 version의 차이 비교 \
**net name** : u_CORE_TOP/u03_BLK_AHD/u001_AHDVE/u008_FAULT_ENC_top/u002_timing_generator/w_h_sync_end_equ[1] \
**Diff TCAP** : 0.977              1.048         **-6.791%** 차이. \
**Path** : /PROJECT_06_PI/1_LAB/PI2/3_MGJUNG/STAR/STAR_ECO_V2/STAR_AURORA_TX_DIFF_eco/tcap.rpt

##### OSTRICH 비교
RPT extraction 시,
CMD > export_sorted_list -plotname eco01_vs_eco02 -datatype tcap -filename eco01_02 \
Case 1) Orgin DEF (no ECO version) : ECO01 DEF -> spef file 비교 \
**Pin Name** : u_CORE_TOP/u02_BLK_VISION/u_isp_top/u_isp_core/u300_yc_process_top/m_C_PROCESS_TOP_10B/m_C_HUE_10B/DP_OP_297_580_8530/placeFE_OFC31958_n3800/Y \
golden cap (eco01) : 0.023854 \
target cap (eco02) : 0.006740 \
absolute difference : 0.017114 \
signed difference : -0.017114 \
percent error : **71.743977** { EXC golden too big EXC target too big} \
Case 2) ECO01 DEF : ECO02 DEF -> spef file 비교 \
**Pin Name** : u_CORE_TOP/u03_BLK_AHD/u001_AHDVE/u008_FAULT_ENC_top/u002_timing_generator/U1087/Y \
0.000533 0.000112 0.000421 -0.000421 78.950570 { EXC golden too small EXC target too small}

-------


<!-- 이 부분은 hidden place 입니다.
#### FLOW 나열 
Full chip extraction 시 ECO_MODE: YES; GPD file을 준다. GPD file 내 inc가 생겼는지 확인 하고나면, spef file 전달.
ECO version 1 up이 된다고 하면, ECO_MODE:YES 와 GPD file은 Full chip extraction 시 나온 GPD file name을 준다. 왜냐하면 해당 gpd file 내 inc라는 dir를 가지고 ECO_flow를 진행하기 때문이다.
이때, dir는 구분하지 않고 full chip extraction 진행된 dir에서 진행하면 좋다. 다만, output으로 나온 spef file은 full chip extraction dir 내 dir를 하나 더 만들어서 보관하도록. (overwrite 되기 때문)
물론, dir를 eco version up이 되면 만들어서 gpd dir를 copy하여 사용하여도 된다. spef file은 NETLIST_INCREMENTAL: NO로 하면 뽑힘.
GPD file 내 inc와 inc0는 ECO01로 뽑힌 version과 origin version을 구분한다. inc0가 origin version이고, inc는 latest. 즉, ECO 01 version 이다.
inc0에서 보면 incrFullInfo file이 있는데 해당 file을 열면 origin def의 path 가 나온다.
그래서 ECO 01 version에서 :run을 진행한다면, origin def path 에 대해서 언급한다. \
ECO version 2 up이 된다고 한다면, gpd file 내 inc와 inc0 inc1이 존재한다. inc0은 origin def에서 진행된 full chip extraction 한 version이고, inc1은 ECO01로 진행될 때 나온 file이다.
따라서, full chip extraction으로 진행된 dir 내에서 진행되어도 inc0 1 2 로 up되면서 문제가 발생되지 않는다. ** 다만, spef file은 overwrite 되기 때문에 유의해야될 필요가 있다.
물론, NETLIST_FILE name을 변경한다면 구분이 가능하다. \
** GPD file 내, README.eco 를 통해서 얼만큼 ECO로 변경되었는지 알 수 있다. ECO_NUM_NETS 와 ECO_NUM_CELLS 등을 확인 가능. -->
