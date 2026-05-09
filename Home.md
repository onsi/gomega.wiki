# Custom Matchers

The community has created several libraries providing custom matchers for common packages or operations.  To contribute a matcher to this list, please open an issue.

* [github.com/tjarratt/gcounterfeiter](https://github.com/tjarratt/gcounterfeiter) - custom matchers for [github.com/maxbrunsfeld/counterfeiter](https://github.com/maxbrunsfeld/counterfeiter) fakes
* [github.com/chendrix/gerrors](https://github.com/chendrix/gerrors) - custom matchers for [github.com/pkg/errors](https://github.com/pkg/errors) errors
* [github.com/BooleanCat/gfile](https://github.com/BooleanCat/gfile) - allows you to make assertions on the contents of files
* [github.com/st3v/glager](https://github.com/st3v/glager) - matchers for lager logging
* [github.com/Benjamintf1/Expanded-Unmarshalled-Matchers](https://github.com/Benjamintf1/Expanded-Unmarshalled-Matchers) - More flexible matchers for JSON and YAML that support matching unordered lists.
* [github.com/mikfreedman/gcsv](https://github.com/mikfreedman/gcsv) - Match Simple CSV Schema for a string
* [github.com/JiaYongfei/respect](https://github.com/JiaYongfei/respect) - Gomega matchers for verifying part fields' equality of a complex struct
* [https://github.com/itbasis/gdecimal](https://github.com/itbasis/gdecimal) - Gomega matchers that help you write effective assertions [Decimal](https://github.com/shopspring/decimal)
* Sawchain is a Go library for K8s YAML-driven testing—powered by [Chainsaw](https://github.com/kyverno/chainsaw). Sawchain currently offers the following matchers:
  * **[MatchYAML](https://pkg.go.dev/github.com/guidewire-oss/sawchain#Sawchain.MatchYAML)** - Checks if a K8s [client.Object](https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/client#Object) matches YAML expectations defined in a template, including full support for Chainsaw [JMESPath](https://jmespath.site/main/) expressions, as well as multi-document matching with "match any document" semantics.
  * **[HaveStatusCondition](https://pkg.go.dev/github.com/guidewire-oss/sawchain#Sawchain.HaveStatusCondition)** - Uses Chainsaw matching to check if a [client.Object](https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/client#Object) has a specific status condition.

