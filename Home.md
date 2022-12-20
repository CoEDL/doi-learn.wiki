DOIs are persistent links to resources. They are commonly used in referencing to provide a link to papers. While a paper may be found on many different sites, the DOI link is a reliable reference to the source. It is usually created by the publisher and linked to the location of the resource on the publisher's site.

You might recognise them:  
`DOI: 10.21437/SLTU.2018-43`  or `http://doi.org/10.21437/SLTU.2018-43`

As well as linking to papers or journal articles, they can also be used to link to the data and scripts that you use in your experiments. This allows other people to cite your data and software, and accurately replicate your experiments. DOIs for datasets are considered to be equivalent with DOIs for other publications.

## How to make them? 

### Minting

Making DOIs is referred to as `minting`. There are many minting services. The Australian Research Data Commons is a service which provides free minting for people with AAF credentials.
https://ardc.edu.au/services/ardc-identifier-services/ardc-datacite-doi-service/

I have been using Zenodo to mint, because it has a good integration with GitHub (where our software has been published) and has options for hosting data. And they have a good step-by-step worksheet for reminding me how to do it each time.

Other options for hosting data: https://www.nature.com/sdata/policies/repositories#general


### Requirements

In brief, this is how to mint a DOI for software in a GitHub repository, and there's a link to the worksheet for the full details. 

Requirements: 
- a dataset or software, let's publish a Python script
- a license, we'll use Apache 
- metadata
- a location, let's use a GitHub repository
- a GitHub account

First, publish the software in a public repository. Add a license so that people know how they can use it. 
![](github-repository.png)

Log into Zenodo with your GitHub account, connect, then you'll see a list of your repositories.

The toggle tells Zenodo to watch the repository and when a release is made, Zenodo will download a zip of the code and mint a DOI. Scroll through your repos to find the one you want to preserve and turn that toggle on.


### Make a release 

Go back to GitHub, make a release in that repo. This creates a zip of the code, tagged with the release number. This release has it's own URL, which you could publish (https://github.com/CoEDL/doi-learn/releases/tag/0.1) but making a DOI is more better. 

![](images/github-release.png)

Jump back to Zenodo to see the results.

![](images/zenodo-release.png)

After creating a DOI, fix the metadata.

Then you can copy and publish the DOI.

### Newer version

Now, the magic.. create a new release in the repository, and Zenodo will update the DOI. You can reference using the master DOI number, or a specific DOI for particular versions. Neat!

![](images/newer_version.png)


## Full guide

[See the "Making Your Code Citable" guide on GitHub.](https://guides.github.com/activities/citable-code/)

## Tips 

Create a `.zenodo.json` file in the root of your project and define metadata there.

Sometimes Zenodo times out.. rather than deleting the release and recreating it, you can attempt to redeliver the webhook. 

![](images/redeliver.png)
