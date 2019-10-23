Welcome to the `governance-ui-components` wiki! This repository is for the frontend interface of Digix's Governance DAO system. Here's a quick guide on developing for the app:

## Development Guidelines

### Creating a Pull Request

When creating a Pull Request, please base your changes on the `develop` branch.

Prepend your commit message with **[FEATURE]** or **[FIX]** to describe the type
of change. Include a description of the changes, as well as a **Test Plan** to
be followed to verify these changes. For bug fixes, please also include steps to
replicate the bug.

Consult the [PR Template](./PULL_REQUEST_TEMPLATE.md) for more information on
how to submit a pull request. Please view PR
[#312](https://github.com/DigixGlobal/governance-ui-components/pull/312) for a
sample commit message to follow.

### General Guidelines

- **Style Guide**: Use styled components when adding new designs to the website.
  You can view the theme variables in
  [src/theme/light.js](https://github.com/DigixGlobal/governance-ui-components/blob/develop/src/theme/light.js).
  Please follow the official
  [Style Guide](https://github.com/DigixGlobal/governance-ui-components/wiki/Style-Guide)
  to keep things consistent and up to standard.
- **data-digix attributes**: Please add `data-digix` attributes to important
  HTML elements. These are used by QA as locators in their automated test scripts.
- **Data Fetching**: New endpoints should be implemented using GraphQL. See
  [here](https://github.com/DigixGlobal/governance-ui-components/tree/develop/src/api/graphql-queries)
  for examples of how these are implemented.

## References

For reference, please view the following materials to familiarize yourself with how the DAO works:

- [Site Manual](https://ipfs.infura.io/ipfs/QmXg8UNeoStwFc561QzRedkpXJRZAnwikobRydjw3CDem9)
- [Governance Model](https://drive.google.com/file/d/1IvtL-iY-cj1W2WfTshchCALYw1VGGyjt/view)
- [Proposal State Diagram](https://github.com/DigixGlobal/dao-contracts/blob/master/doc/digixdao-proposal-state-diagram.jpg)
- [Slides - Introduction to DigixDAO](https://docs.google.com/presentation/d/1AEjYAqywbSgmjDa9Yxl0_fq0WUioDw1DnU4I28BBLy4/edit#slide=id.g1f88252dc4_0_1535)
- [Slides - DigixDAO Tech Spec](https://docs.google.com/presentation/d/1JVpv1tewW-YsBuFSWkaWJ7K_KudWDH4bgQpJ71XFA9U/edit#slide=id.p)
- [Onboarding Notes](https://docs.google.com/document/d/19Zq_cJLhOx2yizBykPqP23nnpoJvRPgfOhwoSKosgSs/edit#)

