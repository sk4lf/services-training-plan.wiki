# Notes

Notes are used to describe something and make notes regarding some details or specifics of implementation. They are highlighted like it is shown below:

> **Note!** 
>
> K0rdent management objects are run in the kcm-system namespace. Child cluster-related objects should be separated from the k0rdent management ones. In this particular test environment, we will deploy all child-related objects into the default namespace.


# Warnings
Warnings are used to draw attention and describe something important. They are highlighted like the following: 

> **Warning!** 
> 
> Options ahead! Please read the options carefully and choose the one that is more suitable for you, either Option A or Option B.
>
> Options:
>
> 2.2.1a (Option A) - Using Make (single VM only) - Recommended
>
> 2.2.1b (Option B) - Manually


# Short command snippets
Sections for showing code and commands to be run. They are highlighted in a code blocks: 

`sudo snap install kubectl --classic`


# File content or code blocks
Specific sections for file content, YAML file, etc. They are highlighted in the same way as a code blocks: 


    spec:
      accessRules:
      - credentials:
        - aws-cluster-identity-cred
        targetNamespaces:
          list:
          - default


# Sections to be changed
Some pieces of the commands, code, or file content should be adjusted for the particular deployment and configuration; those items are highlighted in _italic_ or taken into a "<>" braces and written with CAPS like shown below:

    spec:
      accessRules:
      - credentials:
        - <CREDENTIALS>
        targetNamespaces:
          list:
          - default

# Images
And the images with diagrams or screenshots will look like that:
![image](https://github.com/user-attachments/assets/584f2a01-b0cb-43b6-9df5-7c52aacd82f6)

# Table
This is an example how the table looks like

| Month    | Savings |
| -------- | ------- |
| January  | $250    |
| February | $80     |
| March    | $420    |

# Links

## Topic Links

The links looks like the following

- [Link 1](https://foo.bar)
- [Link 2](https://foo.bar)
- [Link 3](https://foo.bar)
