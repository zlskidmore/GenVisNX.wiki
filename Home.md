# GenVisNX

**An interactive portal for exploring a cancer genomics cohort in the browser.**
It is the next iteration of [GenVisR](https://bioconductor.org/packages/GenVisR/).

You give it a sample sheet and your callers' outputs. It gives you a set of linked pages:

| Page | Shows | From |
|---|---|---|
| **Cohort** | Filter the study by any column of your sample sheet | `cohort.csv` |
| **Copy number** | Where gains, losses and CN-LOH recur across the genome | CNVkit `call.cns`, DRAGEN `cnv.vcf.gz` |
| **Oncoprint** · **Mutation network** · **Mutation landscape** | Which genes are hit and in whom, which co-occur, and burden along the genome. Each gene has a lollipop plot | VEP-annotated VCFs |
| **Structural variants** | The genome as a circle, with each SV as a curve between its breakpoints | DRAGEN or Manta SV VCFs |
| **Clonal architecture** | Clonal vs subclonal genes, fish plots, CCF scatter | PyClone-VI + PhyClone |

The filter you build on the Cohort page follows you to every page and is stored in the
URL. Everything runs on your own computer: **your data never leaves it.**

## Start here

1. **[[Run the Demo|Run-the-Demo]]**: see it working on a made-up cohort. Three commands, nothing to build.
2. **[[Quick Start|Quick-Start]]**: use your own data, step by step.

## More

- [README](https://github.com/zlskidmore/GenVisNX#readme): dependencies, the input
  formats in full, the repository layout, tests.
- [Review guides](https://github.com/zlskidmore/GenVisNX/tree/main/docs/branches): one
  per feature, for how each piece works.
