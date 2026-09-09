---

title: "Phage Display"

date: "2026-09-08"

thumbnail: "/assets/img/thumbnail/experiment-001.png"

---

# What is  Phage Display?

<mark>(My definition)</mark> - Displaying foreign peptide, from the perspepective of phage, on the filamentous phage's virion tip surface consisting of minor coat protein pIII, based on the recombinant DNA technology.  

**Related Concepts: Phage, Virion, Capsid, Transfection**  

**Phage:** Viruses that infect bacteria.  
**Virion:** The virus particles that are released from the host cell.  
**Capsid:** Outer shell of virion, composed of a geometric array of phage coat proteins.   
**Transfection:** The process of introducing foreign DNA into a host cell (Here, the host cell is bacteria, and the foreign DNA is naked phage DNA).  


# History & Principle

1997년에 George P. Smith와 Valery Petrenko가 *Chemical Reviews* 저널에 phage display에 대한 관점을 발표하였다 (Smith and Petrenko, 1997). 이 논문에는 다음과 같은 문장이 포함되어 있다: "Imagine, then, the applied chemist, not as designer of molecules with a particular purpose, but rather as custodian of a highly diverse population of chemicals evolving *in vitro* as if they were organisms subject to natural selection." 즉, chemicals population에서 예를 들어 특정한 biological receptor에 binding하지 않는 chemicals를 주기적으로 제거한다면, 그 population은 결국 receptor에 specific한 방향으로, **automatic (자동적으로)** 진화할 것이라는 것이다. 그리고 만약 chemical population이 충분히 diverse하다면, 아마도 이 **blind** process는 rational design보다 더 나은 결과를 낼 것이다. 앞선 논문에서 Smith와 Petrenko가 설명한 논리가 바로 **phage display**의 배경이라고 생각할 수 있겠다. 그리고 이야기는 다시 2018년의 Smith에 의한 Nobel Lecture로 돌아온다.  

## a. A Phage Primer

![](/assets/img/thumbnail/experiment-001.png)
**Figure 1. Electron micrograph of filamentous virions (left) and the schematic representation that will be used in the essay (right).**  

Bacteria를 감염시키는 phage들은 다양한 virion의 size와 shape을 가지고 있다. 그중에서 filamentous phage는 길고 얇은 (~1 μm long and 6 nm wide) tube-like structure를 가진, eneteric (gut) bacterium *Escherichia* coli를 감염시키는 phage이다. 이 phage의 virion은 몇 천개의 긴 tubular array of major coat protein subunits로 구성된다 (**Figure 1**). 특히 양 끝에 위치한 부위를 각각 두 개의 minor coat protein subunits이 5 copies로 capping하고 있는 것이 특징이다. 즉 4 종류의 minor coat protein subunits가 존재하는 것이다. 그 중에서도 <mark>**pIII**</mark>라는 minor coat protein은 때때로 특이한 꼭지 혹은 손잡이 형태로 virion 끝에서 확인할 수 있다. **Figure 1**에서 볼 수 있듯이, phage chromosome 내에 pIII gene (coat protein gene III)이 존재하고, 현미경 상에서도 확인 가능하다. 참고로 실제 자연에서는 coat protein에 의한 mechanism에 의해 phage DNA가 host cell로 들어가지만, 실험실에서는 **transfection**을 통해 naked phage DNA를 낮은 효율 (infectivity ~1%)로 host cell에 넣을 수 있다.  

## b. Filamentous Phage Display is Born

1983년 7월부터 1984년 8월까지 Smith는 계속해서 연구해오던 coat protein pIII 연구를 위해서 Duke 대학 생화학부 Bob Webster 실험실로 간다 (Filamentous phage biology 연구자). 당시까지 알려졌던 것은 pIII의 5 copies가 virion tip에 N-terminal domain을 통해 surface에 노출되며, 때때로 매우 얇은 threads로 virion과 연결된 특이한 꼭지 형태로 전자현미경 관찰이 가능하다는 것이다. Smith는 당시 다음과 같은 생각을 하게 되었다고 한다: <mark> 'A foriegn protein의 전체 혹은 일부를 phage infection cycle을 크게 손상하지 않으면서 pIII의 노출부에 fusion시키는게 가능할 것 같다. 만약 그렇다면, foreign amino acids가 virion의 tip에 display될 것이고, 이는 antibodies나 receptors와 같은 macromolecules가 접근가능하게 된다.'</mark> 참고로 1984년도 역시 두 gene의 전체 혹은 일부를 합쳐서 recombinant fusion protein을 encoding하는 recombiant gene을 만드는 것은 잘 알려진 DNA technology였다.  

![](/assets/img/thumbnail/experiment-002.png)
**Figure 3. Proposed demonstration that EcoRI peptide was displayed on surface of test phage. See text for details.**  

Smith는 아이디어를 확인하기 위한 toy model로, EcoRI restriction endonuclease의 일부 peptide를 coat protein pIII의 naked DNA에 insert하여 fusion protein을 encoding하는 recombinant gene을 만들었다. 이 "test phage"를 bacterial cell에 감염시키는 실험을 계획하였다 (당시 Duke 대학 옆 연구실인 Modrich's lab에 실험에 필요한 정제된 EcoRI 단백질, EcoRI 유전자, EcoRI에 대한 항체가 모두 존재했다). Test phage에 대한 shcematic discription과 실험 조건은 **Figure 3**에서 확인할 수 있고, 개념을 증명하기 위한 control 및 test experiment가 설계되어있다. 실제 실험 결과, test phage를 antibody에 노출시킨 test experiment를 제외한 모든 control experiment에서 phage의 infectivity는 보존되었다. 즉, test phage는 EcoRI peptide를 virion 표면에 display하며 동시에 infectivity가 거의 동일하다는 것을 확인할 수 있었다. 이 test phage의 실험 결과는 1985년 Smith의 논문에서 확인 가능하다 [(Smith, 1985)](https://www.science.org/doi/10.1126/science.4001944).  

## c. Replacing Screening with Affinity Selection

Phage display가 applications로 technological advance를 가져온 첫 예시를 이 챕터에서 설명할 것이다. 핵심은 당시의 laborous하고 technical한 screening process를 affinity selection으로 대체하여, 거대한 phage-display libraries를 exploring할 수 있도록 만들었다는 점이다. 실험적/전통적 방법론을 공부하는 겸 간략하게 screening process에 대해 정리하겠다.  

### 1) Screening 

당시의 일반적으로 쓰이던 phage expression vector는 $\lambda$gt11 이라는 *E. coli* 감염 phage였다. 이 phage의 chromosome에는 foriegn DNA를 insert할 수 있는 non-phage gene이 있어서, fusion protein을 encoding하는 recombinant gene을 만들기 용이하였다. 이후 phage가 bacterial cell에 감염되면, recombinant gene이 발현되어 (virion이 아닌) cell  내에 축적되는 mechanism을 가졌다. 실제 실험은 recombinant phage와 bacterial cell을 혼합하여 agar plate에 spreading하고, lysogenic cycle (phage가 host를 감염시킨 후, cell을 깨면서 퍼지는 형태)을 거치면서 *opaque lawn* (불투명한 잔디같은 구역)을 관찰하는 형태이다. 이때 각 opaque lawn을 구성하는 plaque는 하나의 virion으로부터 출발한 것이기 때문에, 각 plaque를 *phage clone*이라고 부른다 (참고; filamentous phage는 $\lambda$gt11와 다르게 host cell을 죽이지 않고, cell growth를 낮추는 메커니즘을 가짐. Plaque도 생장 차이로 인해 발생함).  

조금 더 들어가서, 위와 같은 형식으로 한 생명체의 다양한 protein coding genes를 한 번에 $\lambda$gt11 phage에 insert하면, 다양한 collection of phage chromosome을 얻을 수 있게 되는데 이를 *expression library*라고 한다. 이후 이 DNA library가 한 번에 bacterial cell로 감염되어 virions를 만들어내면, 이 역시 하나의 library가 된다 (큰 라이브러리는 약 1000만개 정도의 different phage clones를 포함한다). 여기까지 준비된다면 연구자들은 protein of interest에 binding하는 antibody등을 *probe*로 활용해, 특정한 phage clone이 발현한 protein of interest의 일부로 구성된 fusion protein을 *screening*할 수 있다. 하지만 screening 과정은 앞서 언급했듯 노동력이 들고, technique이 필요하다. 아래의 과정을 모두 거쳐야 당시에 sequencing 등 추가 분석이 가능했다.  

1) Petri dish에 plated된 library virion은 너무 밀집되어 있다.  
2) Plaque를 키울 때는 특별한 membrane disc를 agar surface위에 놓고 몇 시간을 두어, fusion protein molecule이 membrane surface에 immoblized되어야 한다.  
3) Membrane (이때 들어내는 membrane을 *plaque lift*라고 함) 과 agar surface는 추후 target plaque를 확인 후, Petri dish에서 찾기 위해서 marking을 하고 재정렬 가능해야 한다.  
4) 이후 membrane과 antibody를 incubation하고, wash하는 과정을 몇 번 거쳐서 antibody-fusion protein complex를 형성하게 하고 시약을 통해 보라색 점으로 보이게 한다.  
5) *Plaque lift*를 petri dish에 재정렬해서, target plaque의 small region을 찾아내고, 그 region에 해당하는 agar plug를 떼어내 멸균 배지에서 shaking해 liquid에 diffuse 시킨다.  
6) 이후 liquid를 희석해 Petri dish에 도말하고, 다시 2-5) 과정을 거쳐 pure phage clone을 얻는다.  

### 2) Affinity Selection  

앞선 screening에서는 수백 수천개의 fusion protein을 고정하고, 특정한 단백질에 붙는 probe antibody를 이용했다. 이와 반대로 affinity selection은 antibody probe가 고정되고, 수 억개의 fusion proteins를 solution으로 만들어 반응시킨다. 원하는 단백질을 제외하면 모두 씻겨나가고, 적은 양의 rare protein을 얻을 수 있게 된다. 하지만, affinity selection에서는 virion surface의 coat protein으로 존재하는 recombinant fusion protein을 select하기 때문에, bacteria cell 감염을 통해 원하는 만큼 증폭이 가능하다. 즉, **fusion protein과 infectious virion의 물리적 연결**이 phage display를 통한 본질적인 진보라고 볼 수 있다. 이 개념을 통해서 이제는 petri dish에 plating하여 보관할 필요 없고, 수 십억개의 library로부터 binding하는 소수를 쉽고 간단하고 pure clone으로 만들 수 있게 되었다.  

## d. Affinity Selection

Phage display idae를 구체화하기 위해서 필요했던 큰 3가지는, 1) efficient phage-display vector, 2) effective procedure for affinity selection, 3) methods for creating huge phage-display libraries였다. 이중에서 1, 2는 당시 대학원생이었던 Steve Parmley와 함께 연구하였다고 한다.  

이들은 당시 cell immunology의 주요한 개념인 *panning* (antibody 등을 표면에 고정하고, cell surface antigen을 골라내는 방식)의 과정을 참고해서, polystyrene petri dish 표면에 antibody 등 다양한 bond를 유발하는 molecules를 adsorption (대학원 나노생명공학에서 배운 반가운 개념!) 시키고, target virion을 selection하는 과정을 고안하였다.  

![](/assets/img/thumbnail/experiment-003.png)  
**Figure 6. Schemetic diagram of affinity selection.**  

위의 **Figure 6**이 affinity selection의 과정을 잘 보여준다. 첫 단계의 affinity selection round에서는 10~100조개의 virions (1000억 개의 clones)가 unselected library로 test된다. 그 다음 round부터는 이전 round의 selected virions를 amplify하여 input library로 사용한다. 참고로 step 4에서 bound virions를 elution할 때는 trypsin 등의 장내 protease를 사용하여 virion과 displayed peptide 사이의 결합을 끊는 원리를 이용한다. 당시에 이미 enteric bacteria 등을 감염하는 filamentous phage 등은 장내 protease에 내성을 가지는 것이 알려져 있었기 때문에 가능한 방법론이었다.  

하지만 affinity selection의 하나의 문제는 *selector*로 활용되는 antibody 등이 displayed peptide가 아니라 virion 표면 등 어떠한 이유로 선호하는 "target unrelated phages (TUPs)" problem이었다. 때문에 Smith는 selector가 high affinity를 가지는 peptide에 비해, low affinity의 peptide를 선호하는 비율을 *stringency*라는 개념으로 설명했는데, 대표적인 방법이 petri dish 표면에 고정하는 selector의 비율을 낮추는 것이었다. 하지만, 초기 단계부터 바로 적용하면 virion clone이 너무 많아서 실제 binding하지만 선택되지 못한 clone들이 복구될 수 없게 되기 때문에, 2~3 round부터 stringency를 높이는 것을 제안한다.  


## e. 1988 - A Year of Discovery  

이 섹션에서는 Smith가 phage-display에 대한 application 관점을 확장한 계기가 된 사람 또는 논문과의 만남에 대해 설명하고 있다.  

### 1) 1st encounter  

1985년에 affinity selection에 대한 논문을 발표하고, 1988년 Smith는 NIH (National Institute of Health) in Bethesda의 laboratory of Parasitic Diseases에 있던 Vidal de la Cruz와 Tom McCutchan이라는 연구자들을 만난다. 이들은 1985년 논문을 따라서 malaria parasite인 *Plasmodium falciparum*의 antigen을 displaying하는 phage를 제작한 논문을 1988년에 발표했었다. 이들은 phage display를 이용하면 기존의 화학적으로 몇 백 수준의 short peptide를 합성하는 방식 (Mario Geysen에 의해 제안됨)과 비교해서, 한 번에 모든 possibility를 탐색하는 library를 테스트할 수 있다는 점에 대해 논의했다. 이들은 6 residues로 구성된 random peptide library를 만들기 위해서 NNK (N = all nucleotides, K = G or T) codon을 사용하여, $32^6 = 1.074$ billion개 서열로 된 insert를 제작하여, epitope library라는 개념으로 활용할 수 있음을 1988년 Parmley & Smith의 논문에서 제안하였다. 이후 1989년 즈음 Postdoc으로 온 Scott과 함께 random 6-mer peptide library와 monoclonal antibody를 활용해 실제 개념의 증명을 하였고, 이 결과는 1990년 7월에 *Science*에 게재되었다. 

### 2) 2nd & 3rd encounter  

두 번째는 1988년 10월 functional single-chain antibody에 대한 논문을 보고, 만약 이 single chain antibody가 phage display에 활용 가능하다면, 고정된 antigen을 통해서 antibody library를 screening 하는 것이 가능하지 않을까? 라는 아이디어를 얻은 것이다.  

마지막 세번째는, 1988년 12월 Genelabs라는 biotech에서 Jim Larrick이라는 사람이 "Drugs"에도 활용 가능하다는 것을 제안한 일이다. 이러한 이유로, Smith는 기존에 antibody에 고정된 시선을 확장하여 *selector*라는 notation을 사용하기 시작하였다.  


# Applications

## In vitro Evolution of S-Peptide Antagonists by Affinity Maturation  

![](/assets/img/thumbnail/experiment-004.png)  
**Figure 7. Cleavage of ribonuclease with subtilisin and separation of S-protein and S-peptide.**  

Bovine pancreatic ribonuclease (RNase A)는 124개의 아미노산으로 구성된 단백질로, substilisin이라는 protease에 의해 20개의 S-peptide와 104개의 S-protein으로 cleavage된다 (**Figure 7**). 하지만, 이들을 같은 용액 내에 두면 결합하면서 다시 ribonuclease의 activity를 회복하는 특징이 있다.  

Smith는 S-protein을 model receptor, S-peptide를 cognate natural ligand로 이용했다. Ligand는 receptor에 결합시 enzymatic activity를 회복시키는 생리적인 효과를 내는 hormone으로 보고, affinity selection을 통해 random library를 확인하면 drug development 측면에서 agonist 또는 antagonist를 개발할 수 있을 것이라고 생각했다.  

당시 대학원생이었던 Jiana Yu와 함꼐, 그들은 15 mer의 peptide library를 제작하여 (250 million clones), S-protein에 binding하는 peptide를 찾으려고 했다. 하지만, 15 mer에서 가능한 경우의 수인 $3.3 \times 10^{19}$에는 턱없이 부족했기 때문에 이들은 in vitro evolution method인 *affinity maturation*을 개발하였다. 2번째 round부터 stringency를 높이면서 (less selector density), 동시에 unamplified virion에 mutation을 유도하여, 여러 종류의 possible peptide clan들을 제작하여, 최종적으로 더 넓은 구역을 탐색하는 evolution like process를 만든 것이다. 결과론적으로 이 방법은 natural ligand에 비해서 친화도가 떨어지지만, non-mutated library에 비해 상당히 높은 affinity의 peptide를 제공할 수 있었다. 

# What I learned

물론, phage display를 공부한 목적은 현재 진행 중인 연구와 크게 관련되어 있지만, 특히 이 배경지식 공부 과정에서 흥미로웠던 점 중에 하나는 Nobel Lecture essay에서 Smith가 phage display를 설명하는 introduction 부분이었다. Phage display에 핵심이 되는 pIII coat protein에 대해 설명하기 위해서 phage로부터 출발해서, virion, capsid, infection mechanism, filamentous phage structure, 그리고 pIII로 연결하는 과정이 내 연구를 소개하거나 논문을 작성하는 과정에서도 참고해야할 좋은 예시라고 생각했다.  

동시에 phage display가 발전한 history를 보니, 번뜩이는 idea에 기반한 jumping이라기 보다는, 다양한 배경 지식과 당시 상황에 기반한, 그리고 Smith 및 동료들이 원했던 목적에 기반한 rational design에 가깝다는 것을 알 수 있었다.  

마지막으로, library에 관해서 조금 더 고민해보고 싶다. 내가 계속해서 생각하고 있는 것들 중에 하나는 <mark> 최소 단위의 protein sequence space의 known, unknown, functional, non-functional을 구별짓는 일이다. </mark> 어떻게 보면 적절한 library의 사이즈를 결정하거나, 방법론을 개발하는 것도 동일한 생각이 근간에 깔려있을텐데, 이러한 부분들에 대해서는 앞으로도 계속 고민해볼 것 같다. 

# References  

- Nobel Lecture by George P. Smith, ["Phage Display: Simple Evolution in a Petri Dish"](https://www.nobelprize.org/uploads/2018/10/smith-lecture.pdf), 2018/12/8.