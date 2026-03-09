Should I read [the documentation](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)? Yes, but at this very moment, I'm going to watch a tutorial and later read the docs. I'll watch [this](https://www.youtube.com/watch?v=5gsHYdiD6v8) video from [That DevOps Guy](https://www.youtube.com/@MarcelDempers), his content is awesome, go check him out.

So, usually you have to do a `kubectl apply -f foo/bar.yaml`.

I did the whole grafana thingy, so, in this case for example, an easiy way to do this would be with `kubectl apply -f ./grafana`.

But I did the kustomize pattern, you get into kustomize, and you have your `base` and `overlay`, in which, for example, in the "production" overlay you have 5Gi of storage in the PVC or Grafana instead of 1.

> [!NOTE]
> Some sytax changed since the video, refer to `./kustomize/overlays/prod/kustomization.yaml` for the updated version.

In the video, Marcel comments about something interesting, when configmaps are created the pods only read it and **consume it once**, for them to take the updated version of a configmap you need to re-create them. ¿How this applies to Kustomize?, well, if we:

1. Create our resources
2. Apply a specific enviorment (apply the patches)

We will end up with the patches, for example, a resize on a PVC, but the pods won't be recreated. To fix this we will need to completly rely on Kustomize to manage our configs, that meaning that we will need to remove the configmap from the base folder. Then we would need to remove the `behavior: replace`, because we aren't replacing anything, we want kustomize to generate everything on the fly.
