# Staged Deployments

Many organisations have a release team, who are responsible for deploying code into production. This represents a two phase process: build a release package, then release it.

These sorts of deployments are quite possible in Bounce, and can be easy to implement using [StagedDeployTargets](https://github.com/refractalize/bounce/blob/remote_bounce_redux/Bounce.Framework/StagedDeployTargets.cs). The idea is that bounce splits the deployment of your targets into different stages that are executed at different times. The stage is selected with the `/stage` argument to `bounce.exe`:

    bounce WebSite /stage:deploy

(more to come...)