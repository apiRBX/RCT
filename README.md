# Roblox Client Tracker

| Metadata | Details |
| :--- | :--- |
| **Version** | `0.751.0.7511587` |
| **Version Hash** | `version-9b2d1d8c74404035` |
| **Official Release Notes** | [Release Notes 751](https://create.roblox.com/docs/release-notes/release-notes-751) |

---

## Changelog

* Added Class [AnimationBinding](https://create.roblox.com/docs/reference/engine/classes/AnimationBinding) {🔒None} [⬆️Extends: Instance] [🧠Memory: Animation]
  * Added Property [AnimationBinding.SlotName](https://create.roblox.com/docs/reference/engine/classes/AnimationBinding#SlotName) [⚡ThreadSafety: ReadSafe]
  * Added Property [AnimationBinding.Target](https://create.roblox.com/docs/reference/engine/classes/AnimationBinding#Target) [⚡ThreadSafety: ReadSafe]
* Update Class [AssetService](https://create.roblox.com/docs/reference/engine/classes/AssetService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [AssetService.CreatePlatformContentAsync](https://create.roblox.com/docs/reference/engine/classes/AssetService#CreatePlatformContentAsync) (object: Object, assetType: AssetType, options: Dictionary?) -> Content [🏷️ Yields] {🚧AssetCreateUpdate}
* Update Class [AudioEmitter](https://create.roblox.com/docs/reference/engine/classes/AudioEmitter) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Changed ThreadSafety of Function [AudioEmitter.GetWorldCFrame](https://create.roblox.com/docs/reference/engine/classes/AudioEmitter#GetWorldCFrame) from `Unsafe` to `Safe`
  * Changed the security of Function [AudioEmitter.GetWorldCFrame](https://create.roblox.com/docs/reference/engine/classes/AudioEmitter#GetWorldCFrame)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
* Update Class [AudioListener](https://create.roblox.com/docs/reference/engine/classes/AudioListener) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Changed ThreadSafety of Function [AudioListener.GetWorldCFrame](https://create.roblox.com/docs/reference/engine/classes/AudioListener#GetWorldCFrame) from `Unsafe` to `Safe`
  * Changed the security of Function [AudioListener.GetWorldCFrame](https://create.roblox.com/docs/reference/engine/classes/AudioListener#GetWorldCFrame)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
* Added Class [AuthService](https://create.roblox.com/docs/reference/engine/classes/AuthService) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [AuthService.CanPromptAccountLinkAsync](https://create.roblox.com/docs/reference/engine/classes/AuthService#CanPromptAccountLinkAsync) [🏷️ Yields] {🚧Players, Social}
  * Added Function [AuthService.PromptAccountLinkAsync](https://create.roblox.com/docs/reference/engine/classes/AuthService#PromptAccountLinkAsync) [🏷️ Yields] {🚧Players, Social}
* Update Class [StarterGui](https://create.roblox.com/docs/reference/engine/classes/StarterGui) [⬆️Extends: BasePlayerGui] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Changed the capabilities of Property [StarterGui.VirtualCursorMode](https://create.roblox.com/docs/reference/engine/classes/StarterGui#VirtualCursorMode)
    from: {🚧Read: UI}
    to: {🚧Read: UI, PluginOrOpenCloud | Write: PluginOrOpenCloud}
* Update Class [WrapLayer](https://create.roblox.com/docs/reference/engine/classes/WrapLayer) [⬆️Extends: BaseWrap] [🧠Memory: Instances]
  * Added Function [WrapLayer.BeginReferenceFaceBindingPreview](https://create.roblox.com/docs/reference/engine/classes/WrapLayer#BeginReferenceFaceBindingPreview) () -> int {🚧AvatarAppearance}
  * Added Function [WrapLayer.CancelReferenceFaceBindingPreview](https://create.roblox.com/docs/reference/engine/classes/WrapLayer#CancelReferenceFaceBindingPreview) (previewToken: int) -> bool {🚧AvatarAppearance}
  * Added Function [WrapLayer.PreviewReferenceFaceBindingBatch](https://create.roblox.com/docs/reference/engine/classes/WrapLayer#PreviewReferenceFaceBindingBatch) (previewToken: int, operations: Array) -> bool {🚧AvatarAppearance}
* Update Class [BranchService](https://create.roblox.com/docs/reference/engine/classes/BranchService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Property [BranchService.MergeProtocolVersion](https://create.roblox.com/docs/reference/engine/classes/BranchService#MergeProtocolVersion): int [🏷️ Hidden] [⚡ThreadSafety: ReadSafe]
  * Added Function [BranchService.CancelMerge](https://create.roblox.com/docs/reference/engine/classes/BranchService#CancelMerge) () -> null {🚧Assistant}
  * Changed the security of Function [BranchService.CompleteMerge](https://create.roblox.com/docs/reference/engine/classes/BranchService#CompleteMerge)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.CompleteMerge](https://create.roblox.com/docs/reference/engine/classes/BranchService#CompleteMerge)
    from: {🚧None}
    to: {🚧Assistant}
  * Added Function [BranchService.FindInstanceByIdentity](https://create.roblox.com/docs/reference/engine/classes/BranchService#FindInstanceByIdentity) (identity: ScopedInstanceIdentity) -> Instance {🚧Assistant}
  * Changed the security of Function [BranchService.GetInstanceConflicts](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetInstanceConflicts)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.GetInstanceConflicts](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetInstanceConflicts)
    from: {🚧None}
    to: {🚧Assistant}
  * Changed the security of Function [BranchService.GetMergeChanges](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeChanges)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.GetMergeChanges](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeChanges)
    from: {🚧None}
    to: {🚧Assistant}
  * Changed the security of Function [BranchService.GetMergeResolution](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeResolution)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.GetMergeResolution](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeResolution)
    from: {🚧None}
    to: {🚧Assistant}
  * Added Function [BranchService.GetMergeSideEffectChanges](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeSideEffectChanges) () -> DataModelDiff
  * Changed the security of Function [BranchService.GetMergeStatus](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeStatus)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.GetMergeStatus](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeStatus)
    from: {🚧None}
    to: {🚧Assistant}
  * Changed the security of Function [BranchService.SetMergeResolution](https://create.roblox.com/docs/reference/engine/classes/BranchService#SetMergeResolution)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.SetMergeResolution](https://create.roblox.com/docs/reference/engine/classes/BranchService#SetMergeResolution)
    from: {🚧None}
    to: {🚧Assistant}
  * Changed the security of Function [BranchService.ArchiveBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#ArchiveBranchAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.ArchiveBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#ArchiveBranchAsync)
    from: {🚧None}
    to: {🚧Assistant}
  * Changed the parameters of Function [BranchService.CreateBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#CreateBranchAsync)
    from: (sourcePlaceId: int64, sourceVersionNumber: int64, name: string)
    to: (sourcePlaceId: int64, sourceVersionNumber: int64?, name: string)
  * Changed the security of Function [BranchService.CreateBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#CreateBranchAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.CreateBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#CreateBranchAsync)
    from: {🚧None}
    to: {🚧Assistant}
  * Changed the security of Function [BranchService.GetBranchesAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetBranchesAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.GetBranchesAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetBranchesAsync)
    from: {🚧None}
    to: {🚧Assistant}
  * Added Function [BranchService.GetMergeDetailsAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeDetailsAsync) (identities: Array, maxValueBytes: int?) -> Array [🏷️ Yields] {🚧Assistant}
  * Added Function [BranchService.GetMergeSideCopyAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#GetMergeSideCopyAsync) (identity: ScopedInstanceIdentity, side: MergeResolution) -> Instance [🏷️ Yields] {🚧Assistant}
  * Changed the security of Function [BranchService.RestoreBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#RestoreBranchAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.RestoreBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#RestoreBranchAsync)
    from: {🚧None}
    to: {🚧Assistant}
  * Changed the security of Function [BranchService.StartMergeAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#StartMergeAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.StartMergeAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#StartMergeAsync)
    from: {🚧None}
    to: {🚧Assistant}
  * Changed the security of Function [BranchService.UpdateBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#UpdateBranchAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the capabilities of Function [BranchService.UpdateBranchAsync](https://create.roblox.com/docs/reference/engine/classes/BranchService#UpdateBranchAsync)
    from: {🚧None}
    to: {🚧Assistant}
* Update Class [CaptureService](https://create.roblox.com/docs/reference/engine/classes/CaptureService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [CaptureService.SaveScreenshotCaptureWithId](https://create.roblox.com/docs/reference/engine/classes/CaptureService#SaveScreenshotCaptureWithId) (additionalInfo: string = ) -> int64 {🚧Capture}
* Update Class [DeferredAssetManagerService](https://create.roblox.com/docs/reference/engine/classes/DeferredAssetManagerService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [DeferredAssetManagerService.SetSwitchToGameHeld](https://create.roblox.com/docs/reference/engine/classes/DeferredAssetManagerService#SetSwitchToGameHeld) (held: bool) -> null
* Update Class [ExperienceStateCaptureService](https://create.roblox.com/docs/reference/engine/classes/ExperienceStateCaptureService) [⬆️Extends: Instance] [🧠Memory: Internal] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Property [ExperienceStateCaptureService.AnimatedImageLabelSelectionEnabled](https://create.roblox.com/docs/reference/engine/classes/ExperienceStateCaptureService#AnimatedImageLabelSelectionEnabled): bool [🏷️ Hidden] [🏷️ NotReplicated] [⚡ThreadSafety: ReadSafe]
* Update Class [FaceControls](https://create.roblox.com/docs/reference/engine/classes/FaceControls) [⬆️Extends: Instance] [🧠Memory: Animation]
  * Added Function [FaceControls.GetStaticFacialPose](https://create.roblox.com/docs/reference/engine/classes/FaceControls#GetStaticFacialPose) () -> FaceControls {🚧Animation, PluginOrOpenCloud}
  * Added Function [FaceControls.SetStaticFacialPose](https://create.roblox.com/docs/reference/engine/classes/FaceControls#SetStaticFacialPose) (pose: Instance) -> null {🚧Animation, PluginOrOpenCloud}
* Update Class [InstanceFileSyncService](https://create.roblox.com/docs/reference/engine/classes/InstanceFileSyncService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [InstanceFileSyncService.ResumeSyncAsync](https://create.roblox.com/docs/reference/engine/classes/InstanceFileSyncService#ResumeSyncAsync) (instance: Instance, conflictResolution: SyncConflictResolution = Abort) -> string [🏷️ Yields] {🚧PluginOrOpenCloud}
  * Added Function [InstanceFileSyncService.StartSyncAsync](https://create.roblox.com/docs/reference/engine/classes/InstanceFileSyncService#StartSyncAsync) (instance: Instance, path: string, conflictResolution: SyncConflictResolution = Abort) -> string [🏷️ Yields] {🚧PluginOrOpenCloud}
  * Added Function [InstanceFileSyncService.StopSyncAsync](https://create.roblox.com/docs/reference/engine/classes/InstanceFileSyncService#StopSyncAsync) (instance: Instance) -> null [🏷️ Yields] {🚧PluginOrOpenCloud}
* Update Class [LinkedInstanceService](https://create.roblox.com/docs/reference/engine/classes/LinkedInstanceService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [LinkedInstanceService.PublishToAssetAsync](https://create.roblox.com/docs/reference/engine/classes/LinkedInstanceService#PublishToAssetAsync) (root: Instance, options: Dictionary = nil) -> Content [🏷️ Yields] {🚧PluginOrOpenCloud}
* Update Class [MarketplaceService](https://create.roblox.com/docs/reference/engine/classes/MarketplaceService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Event [MarketplaceService.PromptRobuxTransferSubscriptionUpsellRequestedV2](https://create.roblox.com/docs/reference/engine/classes/MarketplaceService#PromptRobuxTransferSubscriptionUpsellRequestedV2)
* Update Class [MaterialService](https://create.roblox.com/docs/reference/engine/classes/MaterialService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [MaterialService.SetUse2022Materials](https://create.roblox.com/docs/reference/engine/classes/MaterialService#SetUse2022Materials) (enabled: bool) -> null {🚧Material, PluginOrOpenCloud}
* Update Class [ModelInfoService](https://create.roblox.com/docs/reference/engine/classes/ModelInfoService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [ModelInfoService.GetSlimEligibilityProblems](https://create.roblox.com/docs/reference/engine/classes/ModelInfoService#GetSlimEligibilityProblems) (model: Model) -> Array
* Update Class [NavigationGenerator](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Property [NavigationGenerator.CFrame](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#CFrame): CFrame {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationGenerator.Enabled](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#Enabled): bool {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationGenerator.GenerationScope](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#GenerationScope): NavigationGenerationScope {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationGenerator.Position](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#Position): Vector3 [🏷️ NotReplicated] {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationGenerator.Radius](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#Radius): int {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationGenerator.WorldCFrame](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#WorldCFrame): CFrame [🏷️ NotReplicated] {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationGenerator.WorldPosition](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#WorldPosition): Vector3 [🏷️ NotReplicated] {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Function [NavigationGenerator.AddNavigationMeshConfiguration](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#AddNavigationMeshConfiguration) (configuration: NavigationMeshConfiguration) -> null {🚧InternalTest}
  * Added Function [NavigationGenerator.RemoveNavigationMeshConfiguration](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator#RemoveNavigationMeshConfiguration) (configuration: NavigationMeshConfiguration) -> null {🚧InternalTest}
* Update Class [NavigationLink](https://create.roblox.com/docs/reference/engine/classes/NavigationLink) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Property [NavigationLink.Bidirectional](https://create.roblox.com/docs/reference/engine/classes/NavigationLink#Bidirectional): bool {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationLink.EndAttachment](https://create.roblox.com/docs/reference/engine/classes/NavigationLink#EndAttachment): Attachment {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationLink.Label](https://create.roblox.com/docs/reference/engine/classes/NavigationLink#Label): string {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationLink.StartAttachment](https://create.roblox.com/docs/reference/engine/classes/NavigationLink#StartAttachment): Attachment {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationLink.TraversalType](https://create.roblox.com/docs/reference/engine/classes/NavigationLink#TraversalType): string {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
* Added Class [NavigationMeshConfiguration](https://create.roblox.com/docs/reference/engine/classes/NavigationMeshConfiguration) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Property [NavigationMeshConfiguration.AgentHeight](https://create.roblox.com/docs/reference/engine/classes/NavigationMeshConfiguration#AgentHeight) {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationMeshConfiguration.AgentMaxSlopeAngle](https://create.roblox.com/docs/reference/engine/classes/NavigationMeshConfiguration#AgentMaxSlopeAngle) {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationMeshConfiguration.AgentMaxStepHeight](https://create.roblox.com/docs/reference/engine/classes/NavigationMeshConfiguration#AgentMaxStepHeight) {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationMeshConfiguration.AgentRadius](https://create.roblox.com/docs/reference/engine/classes/NavigationMeshConfiguration#AgentRadius) {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationMeshConfiguration.SupportedMaterials](https://create.roblox.com/docs/reference/engine/classes/NavigationMeshConfiguration#SupportedMaterials) {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
* Update Class [NavigationModifier](https://create.roblox.com/docs/reference/engine/classes/NavigationModifier) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Property [NavigationModifier.ClearanceScale](https://create.roblox.com/docs/reference/engine/classes/NavigationModifier#ClearanceScale): float {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationModifier.Label](https://create.roblox.com/docs/reference/engine/classes/NavigationModifier#Label): string {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationModifier.Mode](https://create.roblox.com/docs/reference/engine/classes/NavigationModifier#Mode): NavigationModifierMode {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
* Added Class [NavigationPathFollower](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ NotReplicated]
  * Added Property [NavigationPathFollower.AutoGenerateNavigation](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#AutoGenerateNavigation) {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [NavigationPathFollower.Status](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#Status) [🏷️ ReadOnly] [🏷️ NotReplicated] {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Function [NavigationPathFollower.AllowAllTraversalTypes](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#AllowAllTraversalTypes) {🚧InternalTest}
  * Added Function [NavigationPathFollower.EnterLink](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#EnterLink) {🚧InternalTest}
  * Added Function [NavigationPathFollower.ExitLink](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#ExitLink) {🚧InternalTest}
  * Added Function [NavigationPathFollower.GetNextPosition](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#GetNextPosition) {🚧InternalTest}
  * Added Function [NavigationPathFollower.GetNextWaypoint](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#GetNextWaypoint) {🚧InternalTest}
  * Added Function [NavigationPathFollower.GetPreviousWaypoint](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#GetPreviousWaypoint) {🚧InternalTest}
  * Added Function [NavigationPathFollower.Reset](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#Reset) {🚧InternalTest}
  * Added Function [NavigationPathFollower.SetAllowedTraversalTypes](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#SetAllowedTraversalTypes) {🚧InternalTest}
  * Added Function [NavigationPathFollower.SetCosts](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#SetCosts) {🚧InternalTest}
  * Added Function [NavigationPathFollower.SetDestination](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#SetDestination) {🚧InternalTest}
  * Added Function [NavigationPathFollower.Update](https://create.roblox.com/docs/reference/engine/classes/NavigationPathFollower#Update) {🚧InternalTest}
* Update Class [NavigationService](https://create.roblox.com/docs/reference/engine/classes/NavigationService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [NavigationService.CreatePathFollower](https://create.roblox.com/docs/reference/engine/classes/NavigationService#CreatePathFollower) (options: Dictionary = nil) -> NavigationPathFollower {🚧InternalTest}
  * Added Function [NavigationService.ProjectToNavMesh](https://create.roblox.com/docs/reference/engine/classes/NavigationService#ProjectToNavMesh) (position: Vector3, options: Dictionary = nil) -> Vector3? {🚧InternalTest}
  * Added Function [NavigationService.SnapToNavMesh](https://create.roblox.com/docs/reference/engine/classes/NavigationService#SnapToNavMesh) (position: Vector3, options: Dictionary = nil) -> Vector3? {🚧InternalTest}
  * Added Function [NavigationService.FindPathAsync](https://create.roblox.com/docs/reference/engine/classes/NavigationService#FindPathAsync) (start: Vector3, destination: Vector3, options: Dictionary = nil) -> Dictionary [🏷️ Yields] {🚧InternalTest}
* Update Class [Terrain](https://create.roblox.com/docs/reference/engine/classes/Terrain) [⬆️Extends: BasePart] [🧠Memory: Instances] [🏷️ NotCreatable]
  * Added Function [Terrain.AnnounceExpandedTerrainRestart](https://create.roblox.com/docs/reference/engine/classes/Terrain#AnnounceExpandedTerrainRestart) (disconnectAt: double) -> null {🚧Environment}
  * Added Function [Terrain.CancelExpandedTerrainRestart](https://create.roblox.com/docs/reference/engine/classes/Terrain#CancelExpandedTerrainRestart) () -> null {🚧Environment}
  * Added Event [Terrain.ExpandedTerrainRestartAnnounced](https://create.roblox.com/docs/reference/engine/classes/Terrain#ExpandedTerrainRestartAnnounced) {🚧Environment}
  * Added Event [Terrain.ExpandedTerrainRestartCancelled](https://create.roblox.com/docs/reference/engine/classes/Terrain#ExpandedTerrainRestartCancelled) {🚧Environment}
  * Changed the parameters of Event [Terrain.GridBackendReloadRequired](https://create.roblox.com/docs/reference/engine/classes/Terrain#GridBackendReloadRequired)
    from: (wouldUseNewGrid: bool)
    to: (wouldUseNewGrid: bool, previousExpandedTerrain: RolloutState)
  * Added Event [Terrain.ServerExpandedTerrainRestartAnnouncementRequested](https://create.roblox.com/docs/reference/engine/classes/Terrain#ServerExpandedTerrainRestartAnnouncementRequested) {🚧Environment}
  * Added Event [Terrain.ServerExpandedTerrainRestartCancellationRequested](https://create.roblox.com/docs/reference/engine/classes/Terrain#ServerExpandedTerrainRestartCancellationRequested) {🚧Environment}
* Update Class [PermissionsService](https://create.roblox.com/docs/reference/engine/classes/PermissionsService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [PermissionsService.GetAgentFileAccessGrantsAsync](https://create.roblox.com/docs/reference/engine/classes/PermissionsService#GetAgentFileAccessGrantsAsync) () -> Array [🏷️ Yields]
* Update Class [PhysicsSettings](https://create.roblox.com/docs/reference/engine/classes/PhysicsSettings) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Property [PhysicsSettings.CollisionGeomColorByMemory](https://create.roblox.com/docs/reference/engine/classes/PhysicsSettings#CollisionGeomColorByMemory): bool [⚡ThreadSafety: ReadSafe]
* Update Class [PlaceSettings](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [PlaceSettings.GetEnableClimbing](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableClimbing) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableCrouching](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableCrouching) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableFallingDown](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableFallingDown) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableGettingUp](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableGettingUp) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableJumping](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableJumping) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableRunning](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableRunning) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableSitting](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableSitting) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableSprinting](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableSprinting) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableSwimming](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableSwimming) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.GetEnableTurning](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#GetEnableTurning) () -> bool {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableClimbing](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableClimbing) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableCrouching](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableCrouching) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableFallingDown](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableFallingDown) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableGettingUp](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableGettingUp) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableJumping](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableJumping) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableRunning](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableRunning) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableSitting](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableSitting) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableSprinting](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableSprinting) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableSwimming](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableSwimming) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Added Function [PlaceSettings.SetEnableTurning](https://create.roblox.com/docs/reference/engine/classes/PlaceSettings#SetEnableTurning) (enabled: bool) -> null {🚧PluginOrOpenCloud}
  * Removed Function PlaceSettings.GetAnimationClipsMode
  * Removed Function PlaceSettings.GetAppearanceMode
  * Removed Function PlaceSettings.GetAvatarType
  * Removed Function PlaceSettings.GetCustomAccessoryMode
  * Removed Function PlaceSettings.GetCustomBackAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomBackAccessoryId
  * Removed Function PlaceSettings.GetCustomClassicPantsAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomClassicPantsAccessoryId
  * Removed Function PlaceSettings.GetCustomClassicShirtsAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomClassicShirtsAccessoryId
  * Removed Function PlaceSettings.GetCustomClassicTShirtsAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomClassicTShirtsAccessoryId
  * Removed Function PlaceSettings.GetCustomClimbAnimationEnabled
  * Removed Function PlaceSettings.GetCustomClimbAnimationId
  * Removed Function PlaceSettings.GetCustomClothingMode
  * Removed Function PlaceSettings.GetCustomDressSkirtAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomDressSkirtAccessoryId
  * Removed Function PlaceSettings.GetCustomEyebrowEnabled
  * Removed Function PlaceSettings.GetCustomEyebrowId
  * Removed Function PlaceSettings.GetCustomEyelashEnabled
  * Removed Function PlaceSettings.GetCustomEyelashId
  * Removed Function PlaceSettings.GetCustomFaceAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomFaceAccessoryId
  * Removed Function PlaceSettings.GetCustomFaceEnabled
  * Removed Function PlaceSettings.GetCustomFaceId
  * Removed Function PlaceSettings.GetCustomFallAnimationEnabled
  * Removed Function PlaceSettings.GetCustomFallAnimationId
  * Removed Function PlaceSettings.GetCustomFrontAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomFrontAccessoryId
  * Removed Function PlaceSettings.GetCustomHairAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomHairAccessoryId
  * Removed Function PlaceSettings.GetCustomHeadAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomHeadAccessoryId
  * Removed Function PlaceSettings.GetCustomHeadEnabled
  * Removed Function PlaceSettings.GetCustomHeadId
  * Removed Function PlaceSettings.GetCustomIdleAlt1AnimationEnabled
  * Removed Function PlaceSettings.GetCustomIdleAlt1AnimationId
  * Removed Function PlaceSettings.GetCustomIdleAnimationEnabled
  * Removed Function PlaceSettings.GetCustomIdleAnimationId
  * Removed Function PlaceSettings.GetCustomJacketAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomJacketAccessoryId
  * Removed Function PlaceSettings.GetCustomJumpAnimationEnabled
  * Removed Function PlaceSettings.GetCustomJumpAnimationId
  * Removed Function PlaceSettings.GetCustomLeftArmEnabled
  * Removed Function PlaceSettings.GetCustomLeftArmId
  * Removed Function PlaceSettings.GetCustomLeftLegEnabled
  * Removed Function PlaceSettings.GetCustomLeftLegId
  * Removed Function PlaceSettings.GetCustomLeftShoesAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomLeftShoesAccessoryId
  * Removed Function PlaceSettings.GetCustomMoodEnabled
  * Removed Function PlaceSettings.GetCustomMoodId
  * Removed Function PlaceSettings.GetCustomNeckAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomNeckAccessoryId
  * Removed Function PlaceSettings.GetCustomPantsAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomPantsAccessoryId
  * Removed Function PlaceSettings.GetCustomRightArmEnabled
  * Removed Function PlaceSettings.GetCustomRightArmId
  * Removed Function PlaceSettings.GetCustomRightLegEnabled
  * Removed Function PlaceSettings.GetCustomRightLegId
  * Removed Function PlaceSettings.GetCustomRightShoesAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomRightShoesAccessoryId
  * Removed Function PlaceSettings.GetCustomRunAnimationEnabled
  * Removed Function PlaceSettings.GetCustomRunAnimationId
  * Removed Function PlaceSettings.GetCustomShirtAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomShirtAccessoryId
  * Removed Function PlaceSettings.GetCustomShortsAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomShortsAccessoryId
  * Removed Function PlaceSettings.GetCustomShoulderAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomShoulderAccessoryId
  * Removed Function PlaceSettings.GetCustomSweaterAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomSweaterAccessoryId
  * Removed Function PlaceSettings.GetCustomSwimAnimationEnabled
  * Removed Function PlaceSettings.GetCustomSwimAnimationId
  * Removed Function PlaceSettings.GetCustomSwimIdleAnimationEnabled
  * Removed Function PlaceSettings.GetCustomSwimIdleAnimationId
  * Removed Function PlaceSettings.GetCustomTShirtAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomTShirtAccessoryId
  * Removed Function PlaceSettings.GetCustomTorsoEnabled
  * Removed Function PlaceSettings.GetCustomTorsoId
  * Removed Function PlaceSettings.GetCustomWaistAccessoryEnabled
  * Removed Function PlaceSettings.GetCustomWaistAccessoryId
  * Removed Function PlaceSettings.GetCustomWalkAnimationEnabled
  * Removed Function PlaceSettings.GetCustomWalkAnimationId
  * Removed Function PlaceSettings.SetAnimationClipsMode
  * Removed Function PlaceSettings.SetAppearanceMode
  * Removed Function PlaceSettings.SetAvatarType
  * Removed Function PlaceSettings.SetCustomAccessoryMode
  * Removed Function PlaceSettings.SetCustomBackAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomBackAccessoryId
  * Removed Function PlaceSettings.SetCustomClassicPantsAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomClassicPantsAccessoryId
  * Removed Function PlaceSettings.SetCustomClassicShirtsAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomClassicShirtsAccessoryId
  * Removed Function PlaceSettings.SetCustomClassicTShirtsAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomClassicTShirtsAccessoryId
  * Removed Function PlaceSettings.SetCustomClimbAnimationEnabled
  * Removed Function PlaceSettings.SetCustomClimbAnimationId
  * Removed Function PlaceSettings.SetCustomClothingMode
  * Removed Function PlaceSettings.SetCustomDressSkirtAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomDressSkirtAccessoryId
  * Removed Function PlaceSettings.SetCustomEyebrowEnabled
  * Removed Function PlaceSettings.SetCustomEyebrowId
  * Removed Function PlaceSettings.SetCustomEyelashEnabled
  * Removed Function PlaceSettings.SetCustomEyelashId
  * Removed Function PlaceSettings.SetCustomFaceAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomFaceAccessoryId
  * Removed Function PlaceSettings.SetCustomFaceEnabled
  * Removed Function PlaceSettings.SetCustomFaceId
  * Removed Function PlaceSettings.SetCustomFallAnimationEnabled
  * Removed Function PlaceSettings.SetCustomFallAnimationId
  * Removed Function PlaceSettings.SetCustomFrontAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomFrontAccessoryId
  * Removed Function PlaceSettings.SetCustomHairAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomHairAccessoryId
  * Removed Function PlaceSettings.SetCustomHeadAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomHeadAccessoryId
  * Removed Function PlaceSettings.SetCustomHeadEnabled
  * Removed Function PlaceSettings.SetCustomHeadId
  * Removed Function PlaceSettings.SetCustomIdleAlt1AnimationEnabled
  * Removed Function PlaceSettings.SetCustomIdleAlt1AnimationId
  * Removed Function PlaceSettings.SetCustomIdleAnimationEnabled
  * Removed Function PlaceSettings.SetCustomIdleAnimationId
  * Removed Function PlaceSettings.SetCustomJacketAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomJacketAccessoryId
  * Removed Function PlaceSettings.SetCustomJumpAnimationEnabled
  * Removed Function PlaceSettings.SetCustomJumpAnimationId
  * Removed Function PlaceSettings.SetCustomLeftArmEnabled
  * Removed Function PlaceSettings.SetCustomLeftArmId
  * Removed Function PlaceSettings.SetCustomLeftLegEnabled
  * Removed Function PlaceSettings.SetCustomLeftLegId
  * Removed Function PlaceSettings.SetCustomLeftShoesAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomLeftShoesAccessoryId
  * Removed Function PlaceSettings.SetCustomMoodEnabled
  * Removed Function PlaceSettings.SetCustomMoodId
  * Removed Function PlaceSettings.SetCustomNeckAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomNeckAccessoryId
  * Removed Function PlaceSettings.SetCustomPantsAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomPantsAccessoryId
  * Removed Function PlaceSettings.SetCustomRightArmEnabled
  * Removed Function PlaceSettings.SetCustomRightArmId
  * Removed Function PlaceSettings.SetCustomRightLegEnabled
  * Removed Function PlaceSettings.SetCustomRightLegId
  * Removed Function PlaceSettings.SetCustomRightShoesAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomRightShoesAccessoryId
  * Removed Function PlaceSettings.SetCustomRunAnimationEnabled
  * Removed Function PlaceSettings.SetCustomRunAnimationId
  * Removed Function PlaceSettings.SetCustomShirtAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomShirtAccessoryId
  * Removed Function PlaceSettings.SetCustomShortsAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomShortsAccessoryId
  * Removed Function PlaceSettings.SetCustomShoulderAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomShoulderAccessoryId
  * Removed Function PlaceSettings.SetCustomSweaterAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomSweaterAccessoryId
  * Removed Function PlaceSettings.SetCustomSwimAnimationEnabled
  * Removed Function PlaceSettings.SetCustomSwimAnimationId
  * Removed Function PlaceSettings.SetCustomSwimIdleAnimationEnabled
  * Removed Function PlaceSettings.SetCustomSwimIdleAnimationId
  * Removed Function PlaceSettings.SetCustomTShirtAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomTShirtAccessoryId
  * Removed Function PlaceSettings.SetCustomTorsoEnabled
  * Removed Function PlaceSettings.SetCustomTorsoId
  * Removed Function PlaceSettings.SetCustomWaistAccessoryEnabled
  * Removed Function PlaceSettings.SetCustomWaistAccessoryId
  * Removed Function PlaceSettings.SetCustomWalkAnimationEnabled
  * Removed Function PlaceSettings.SetCustomWalkAnimationId
* Added Class [PlayerRole](https://create.roblox.com/docs/reference/engine/classes/PlayerRole) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotBrowsable]
  * Added Property [PlayerRole.Color](https://create.roblox.com/docs/reference/engine/classes/PlayerRole#Color) {🚧Read: Chat | Write: Chat} [⚡ThreadSafety: ReadSafe]
  * Added Property [PlayerRole.Priority](https://create.roblox.com/docs/reference/engine/classes/PlayerRole#Priority) {🚧Read: Chat | Write: Chat} [⚡ThreadSafety: ReadSafe]
  * Added Property [PlayerRole.Text](https://create.roblox.com/docs/reference/engine/classes/PlayerRole#Text) {🚧Read: Chat | Write: PluginOrOpenCloud} [⚡ThreadSafety: ReadSafe]
* Update Class [Plugin](https://create.roblox.com/docs/reference/engine/classes/Plugin) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable]
  * Added Function [Plugin.GetSettingAsync](https://create.roblox.com/docs/reference/engine/classes/Plugin#GetSettingAsync) (key: string) -> Variant [🏷️ Yields]
  * Added Function [Plugin.SetSettingAsync](https://create.roblox.com/docs/reference/engine/classes/Plugin#SetSettingAsync) (key: string, value: Variant) -> null [🏷️ Yields]
* Update Class [PluginDebugService](https://create.roblox.com/docs/reference/engine/classes/PluginDebugService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [PluginDebugService.DebugPluginAsync](https://create.roblox.com/docs/reference/engine/classes/PluginDebugService#DebugPluginAsync) (pluginId: string) -> null [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginDebugService.DiscardPluginAsync](https://create.roblox.com/docs/reference/engine/classes/PluginDebugService#DiscardPluginAsync) (pluginId: string) -> null [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginDebugService.ReloadPluginAsync](https://create.roblox.com/docs/reference/engine/classes/PluginDebugService#ReloadPluginAsync) (pluginId: string) -> null [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginDebugService.SavePluginAsync](https://create.roblox.com/docs/reference/engine/classes/PluginDebugService#SavePluginAsync) (pluginId: string, expectedRevision: string?) -> Tuple [🏷️ Yields] {🚧Assistant}
* Added Class [PluginService](https://create.roblox.com/docs/reference/engine/classes/PluginService) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [PluginService.CreatePluginAsync](https://create.roblox.com/docs/reference/engine/classes/PluginService#CreatePluginAsync) [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginService.DeleteLocalPluginAsync](https://create.roblox.com/docs/reference/engine/classes/PluginService#DeleteLocalPluginAsync) [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginService.GetLocalPluginRevisionAsync](https://create.roblox.com/docs/reference/engine/classes/PluginService#GetLocalPluginRevisionAsync) [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginService.InstallCloudPluginAsync](https://create.roblox.com/docs/reference/engine/classes/PluginService#InstallCloudPluginAsync) [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginService.ListBuiltInPluginsAsync](https://create.roblox.com/docs/reference/engine/classes/PluginService#ListBuiltInPluginsAsync) [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginService.ListCloudPluginsAsync](https://create.roblox.com/docs/reference/engine/classes/PluginService#ListCloudPluginsAsync) [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginService.ListLocalPluginsAsync](https://create.roblox.com/docs/reference/engine/classes/PluginService#ListLocalPluginsAsync) [🏷️ Yields] {🚧Assistant}
  * Added Function [PluginService.UninstallCloudPluginAsync](https://create.roblox.com/docs/reference/engine/classes/PluginService#UninstallCloudPluginAsync) [🏷️ Yields] {🚧Assistant}
* Update Class [QueueMessage](https://create.roblox.com/docs/reference/engine/classes/QueueMessage) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ NotReplicated]
  * Added Property [QueueMessage.IsFinalDelivery](https://create.roblox.com/docs/reference/engine/classes/QueueMessage#IsFinalDelivery): bool [🏷️ ReadOnly] [🏷️ NotReplicated] {🚧Read: DataStore | Write: DataStore} [⚡ThreadSafety: ReadSafe]
* Update Class [RunService](https://create.roblox.com/docs/reference/engine/classes/RunService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Changed the parameters of Function [RunService.BindToAnimation](https://create.roblox.com/docs/reference/engine/classes/RunService#BindToAnimation)
    from: (function: Function, frequency: StepFrequency = Hz30, priority: int = 2000)
    to: (function: Function, frequency: StepFrequency = Hz60, priority: int = 2000)
  * Changed the parameters of Function [RunService.BindToAnimationParallel](https://create.roblox.com/docs/reference/engine/classes/RunService#BindToAnimationParallel)
    from: (function: Function, frequency: StepFrequency = Hz30, priority: int = 2000)
    to: (function: Function, frequency: StepFrequency = Hz60, priority: int = 2000)
  * Changed the parameters of Function [RunService.BindToSimulation](https://create.roblox.com/docs/reference/engine/classes/RunService#BindToSimulation)
    from: (function: Function, frequency: StepFrequency = Hz30, priority: int = 2000)
    to: (function: Function, frequency: StepFrequency = Hz60, priority: int = 2000)
  * Changed the parameters of Function [RunService.BindToSimulationParallel](https://create.roblox.com/docs/reference/engine/classes/RunService#BindToSimulationParallel)
    from: (function: Function, frequency: StepFrequency = Hz30, priority: int = 2000)
    to: (function: Function, frequency: StepFrequency = Hz60, priority: int = 2000)
* Update Class [ScriptDiagnosticsService](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [ScriptDiagnosticsService.OpenDiagnosticLink](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService#OpenDiagnosticLink) (uri: string, diagnosticIndex: int) -> null
  * Removed Function ScriptDiagnosticsService.OpenDiagnosticDocumentation
* Update Class [ScriptEditorService](https://create.roblox.com/docs/reference/engine/classes/ScriptEditorService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [ScriptEditorService.OpenContentMapTextAsync](https://create.roblox.com/docs/reference/engine/classes/ScriptEditorService#OpenContentMapTextAsync) (path: string, options: Dictionary = nil) -> Tuple [🏷️ Yields]
* Update Class [SerializationService](https://create.roblox.com/docs/reference/engine/classes/SerializationService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [SerializationService.ExportContentToBufferAsync](https://create.roblox.com/docs/reference/engine/classes/SerializationService#ExportContentToBufferAsync) (instances: Instances, format: ContentExportFormat, params: Dictionary = nil) -> Dictionary [🏷️ Yields] {🚧PluginOrOpenCloud}
* Update Class [DataModel](https://create.roblox.com/docs/reference/engine/classes/DataModel) [⬆️Extends: ServiceProvider] [🧠Memory: Instances] [🏷️ NotCreatable]
  * Added Function [DataModel.GetVipServerNumericId](https://create.roblox.com/docs/reference/engine/classes/DataModel#GetVipServerNumericId) () -> int64
* Update Class [SocialService](https://create.roblox.com/docs/reference/engine/classes/SocialService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Changed the parameters of Event [SocialService.ShowPromptFeedbackSubmission](https://create.roblox.com/docs/reference/engine/classes/SocialService#ShowPromptFeedbackSubmission)
    from: (feedbackType: FeedbackType)
    to: (feedbackType: FeedbackType, promptOptions: Dictionary?)
* Update Class [Studio](https://create.roblox.com/docs/reference/engine/classes/Studio) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Property [Studio.Allow Local Plugins To Create Assets](https://create.roblox.com/docs/reference/engine/classes/Studio#Allow%20Local%20Plugins%20To%20Create%20Assets): bool [⚡ThreadSafety: ReadSafe]
  * Added Property [Studio.CameraLogarithmicZoom](https://create.roblox.com/docs/reference/engine/classes/Studio#CameraLogarithmicZoom): bool [⚡ThreadSafety: ReadSafe]
  * Added Property [Studio.CameraMode](https://create.roblox.com/docs/reference/engine/classes/Studio#CameraMode): StudioCameraMode [🏷️ NotReplicated] [⚡ThreadSafety: ReadSafe]
  * Added Property [Studio.CameraZoomStep](https://create.roblox.com/docs/reference/engine/classes/Studio#CameraZoomStep): float [⚡ThreadSafety: ReadSafe]
* Update Class [TestService](https://create.roblox.com/docs/reference/engine/classes/TestService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ Service]
  * Added Function [TestService.RegisterRunner](https://create.roblox.com/docs/reference/engine/classes/TestService#RegisterRunner) (name: string, runner: Dictionary) -> null {🚧InternalTest}
* Update Class [TextChannel](https://create.roblox.com/docs/reference/engine/classes/TextChannel) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Changed the parameters of Function [TextChannel.SendDictatedSpeechAsync](https://create.roblox.com/docs/reference/engine/classes/TextChannel#SendDictatedSpeechAsync)
    from: (message: string)
    to: (message: string, telemetryData: Dictionary = nil)
  * Changed the parameters of Function [TextChannel.SendInternalAsync](https://create.roblox.com/docs/reference/engine/classes/TextChannel#SendInternalAsync)
    from: (message: string, metadata: string = )
    to: (message: string, metadata: string = , telemetryData: Dictionary = nil)
  * Changed the parameters of Function [TextChannel.SendPresetAsync](https://create.roblox.com/docs/reference/engine/classes/TextChannel#SendPresetAsync)
    from: (presetId: string)
    to: (presetId: string, telemetryData: Dictionary = nil)
* Update Class [TextChatService](https://create.roblox.com/docs/reference/engine/classes/TextChatService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Changed the parameters of Function [TextChatService.SendDictatedSpeechUniverseChatAsync](https://create.roblox.com/docs/reference/engine/classes/TextChatService#SendDictatedSpeechUniverseChatAsync)
    from: (text: string)
    to: (text: string, telemetryData: Dictionary = nil)
  * Changed the parameters of Function [TextChatService.SendUniverseChatMessageAsync](https://create.roblox.com/docs/reference/engine/classes/TextChatService#SendUniverseChatMessageAsync)
    from: (text: string, metadata: string)
    to: (text: string, metadata: string, telemetryData: Dictionary = nil)
  * Changed the parameters of Function [TextChatService.SendUniverseChatPresetAsync](https://create.roblox.com/docs/reference/engine/classes/TextChatService#SendUniverseChatPresetAsync)
    from: (presetId: string)
    to: (presetId: string, telemetryData: Dictionary = nil)
* Update Class [WindowProtocolService](https://create.roblox.com/docs/reference/engine/classes/WindowProtocolService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [WindowProtocolService.IsFullscreen](https://create.roblox.com/docs/reference/engine/classes/WindowProtocolService#IsFullscreen) (windowId: int) -> bool
  * Added Function [WindowProtocolService.SetFullscreen](https://create.roblox.com/docs/reference/engine/classes/WindowProtocolService#SetFullscreen) (windowId: int, enabled: bool, context: Dictionary) -> bool
  * Added Event [WindowProtocolService.OnFullscreenChanged](https://create.roblox.com/docs/reference/engine/classes/WindowProtocolService#OnFullscreenChanged)
* Added Class [TestDiscovery](https://create.roblox.com/docs/reference/engine/classes/TestDiscovery) {🔒None} [⬆️Extends: Object] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ NotReplicated]
  * Added Function [TestDiscovery.DeclareTest](https://create.roblox.com/docs/reference/engine/classes/TestDiscovery#DeclareTest) {🚧InternalTest}
  * Added Function [TestDiscovery.IsOpen](https://create.roblox.com/docs/reference/engine/classes/TestDiscovery#IsOpen) {🚧InternalTest}
  * Added Function [TestDiscovery.ReportError](https://create.roblox.com/docs/reference/engine/classes/TestDiscovery#ReportError) {🚧InternalTest}
* Added Class [TestRunRequest](https://create.roblox.com/docs/reference/engine/classes/TestRunRequest) {🔒None} [⬆️Extends: Object] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ NotReplicated]
  * Added Function [TestRunRequest.GetTests](https://create.roblox.com/docs/reference/engine/classes/TestRunRequest#GetTests) {🚧InternalTest}
  * Added Function [TestRunRequest.ReportResult](https://create.roblox.com/docs/reference/engine/classes/TestRunRequest#ReportResult) {🚧InternalTest}
  * Added Function [TestRunRequest.ReportStarted](https://create.roblox.com/docs/reference/engine/classes/TestRunRequest#ReportStarted) {🚧InternalTest}
* Update Class [TestRunResult](https://create.roblox.com/docs/reference/engine/classes/TestRunResult) [⬆️Extends: Object] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ NotReplicated]
  * Added Property [TestRunResult.Cancelled](https://create.roblox.com/docs/reference/engine/classes/TestRunResult#Cancelled): int [🏷️ ReadOnly] [🏷️ NotReplicated] {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [TestRunResult.TimedOut](https://create.roblox.com/docs/reference/engine/classes/TestRunResult#TimedOut): int [🏷️ ReadOnly] [🏷️ NotReplicated] {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
  * Added Property [TestRunResult.Unsupported](https://create.roblox.com/docs/reference/engine/classes/TestRunResult#Unsupported): int [🏷️ ReadOnly] [🏷️ NotReplicated] {🚧Read: InternalTest | Write: InternalTest} [⚡ThreadSafety: ReadSafe]
* Added Enum [AccountLinkAvailability](https://create.roblox.com/docs/reference/engine/enums/AccountLinkAvailability)
  * Added EnumItem `Available` (0)
  * Added EnumItem `DeviceIneligible` (1)
  * Added EnumItem `PlayerIneligible` (2)
* Added Enum [ContentExportFormat](https://create.roblox.com/docs/reference/engine/enums/ContentExportFormat)
  * Added EnumItem `Gltf` (0)
  * Added EnumItem `Obj` (1)
* Added Enum [ContentExportIssue](https://create.roblox.com/docs/reference/engine/enums/ContentExportIssue)
  * Added EnumItem `PermissionNotGranted` (0)
  * Added EnumItem `GeometryUnavailable` (1)
  * Added EnumItem `TextureUnavailable` (2)
  * Added EnumItem `BonesCollapsed` (3)
  * Added EnumItem `SkinningUnavailable` (4)
  * Added EnumItem `InvalidSkinningData` (5)
* Added Enum [MergeConflictType](https://create.roblox.com/docs/reference/engine/enums/MergeConflictType)
  * Added EnumItem `DivergedProperty` (0)
  * Added EnumItem `RemovedModifiedInstance` (1)
  * Added EnumItem `Cycle` (2)
  * Added EnumItem `DanglingParent` (3)
  * Added EnumItem `DanglingReference` (4)
  * Added EnumItem `PropertyConsistency` (5)
* Update Enum [MergeStatus](https://create.roblox.com/docs/reference/engine/enums/MergeStatus)
  * Added EnumItem `Recovering` (3)
* Added Enum [NavigationGenerationScope](https://create.roblox.com/docs/reference/engine/enums/NavigationGenerationScope)
  * Added EnumItem `All` (0)
  * Added EnumItem `Include` (1)
  * Added EnumItem `Agent` (2)
* Added Enum [NavigationModifierMode](https://create.roblox.com/docs/reference/engine/enums/NavigationModifierMode)
  * Added EnumItem `Obstacle` (0)
  * Added EnumItem `Ignored` (1)
  * Added EnumItem `Excluded` (2)
* Added Enum [NavigationPathFollowerStatus](https://create.roblox.com/docs/reference/engine/enums/NavigationPathFollowerStatus)
  * Added EnumItem `Ready` (0)
  * Added EnumItem `Waiting` (1)
  * Added EnumItem `TraversingPath` (2)
  * Added EnumItem `TraversingLink` (3)
  * Added EnumItem `Arrived` (4)
  * Added EnumItem `Failed` (5)
* Added Enum [NavigationPathStatus](https://create.roblox.com/docs/reference/engine/enums/NavigationPathStatus)
  * Added EnumItem `Complete` (0)
  * Added EnumItem `Partial` (1)
  * Added EnumItem `InvalidStart` (2)
  * Added EnumItem `Canceled` (3)
* Added Enum [PromptAccountLinkResult](https://create.roblox.com/docs/reference/engine/enums/PromptAccountLinkResult)
  * Added EnumItem `ExternalFlowStarted` (0)
  * Added EnumItem `InExperienceFlowClosed` (1)
  * Added EnumItem `DeviceIneligible` (2)
  * Added EnumItem `PlayerIneligible` (3)
  * Added EnumItem `ExperienceIneligible` (4)
  * Added EnumItem `Failed` (5)
* Added Enum [SlimEligibilityProblemType](https://create.roblox.com/docs/reference/engine/enums/SlimEligibilityProblemType)
  * Added EnumItem `Unknown` (0)
  * Added EnumItem `PartNotAnchored` (1)
  * Added EnumItem `HasHumanoid` (2)
  * Added EnumItem `CsgMissingAssetId` (3)
  * Added EnumItem `AncestorIsSlimEnabled` (4)
* Added Enum [StudioCameraMode](https://create.roblox.com/docs/reference/engine/enums/StudioCameraMode)
  * Added EnumItem `Adaptive` (0)
  * Added EnumItem `FirstPerson` (1)
  * Added EnumItem `Orbit` (2)
* Added Enum [SyncConflictResolution](https://create.roblox.com/docs/reference/engine/enums/SyncConflictResolution)
  * Added EnumItem `Abort` (0)
  * Added EnumItem `KeepStudio` (1)
  * Added EnumItem `KeepDisk` (2)
* Update Enum [TestCaseStatus](https://create.roblox.com/docs/reference/engine/enums/TestCaseStatus)
  * Added EnumItem `Cancelled` (4)
  * Added EnumItem `Unsupported` (5)
* Update Enum [TextInputType](https://create.roblox.com/docs/reference/engine/enums/TextInputType)
  * Added EnumItem `AlphanumericCode` (11)
