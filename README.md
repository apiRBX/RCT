# Roblox Client Tracker

| Metadata | Details |
| :--- | :--- |
| **Version** | `0.749.0.7491426` |
| **Version Hash** | `version-7f4fdf0456f844a4` |
| **Official Release Notes** | [Release Notes 749](https://create.roblox.com/docs/release-notes/release-notes-749) |

---

## Changelog

* Update Class [AdService](https://create.roblox.com/docs/reference/engine/classes/AdService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [AdService.GetInterstitialAdStatus](https://create.roblox.com/docs/reference/engine/classes/AdService#GetInterstitialAdStatus) () -> string {🚧Monetization}
* Update Class [AnimationClipProvider](https://create.roblox.com/docs/reference/engine/classes/AnimationClipProvider) [⬆️Extends: Instance] [🧠Memory: Animation] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Changed the security of Function [AnimationClipProvider.GetAnimatedImageClipsChangedSignal](https://create.roblox.com/docs/reference/engine/classes/AnimationClipProvider#GetAnimatedImageClipsChangedSignal)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationClipProvider.AddAnimatedImageClipAsync](https://create.roblox.com/docs/reference/engine/classes/AnimationClipProvider#AddAnimatedImageClipAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationClipProvider.GetAnimatedImageClipFramesAsync](https://create.roblox.com/docs/reference/engine/classes/AnimationClipProvider#GetAnimatedImageClipFramesAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationClipProvider.GetAnimatedImageClipsAsync](https://create.roblox.com/docs/reference/engine/classes/AnimationClipProvider#GetAnimatedImageClipsAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationClipProvider.GetAnimatedImageFrameIndexAtTimeAsync](https://create.roblox.com/docs/reference/engine/classes/AnimationClipProvider#GetAnimatedImageFrameIndexAtTimeAsync)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
* Update Class [AnimationPlayer](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer) [⬆️Extends: Instance] [🧠Memory: Animation]
  * Changed the security of Property [AnimationPlayer.AnimationContent](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#AnimationContent)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Property [AnimationPlayer.AutoPlay](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#AutoPlay)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Property [AnimationPlayer.Enabled](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#Enabled)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Property [AnimationPlayer.IsPlaying](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#IsPlaying)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Property [AnimationPlayer.Loop](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#Loop)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Property [AnimationPlayer.Speed](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#Speed)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Property [AnimationPlayer.TimePosition](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#TimePosition)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationPlayer.GetParameter](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#GetParameter)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationPlayer.Pause](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#Pause)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationPlayer.Play](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#Play)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationPlayer.SetParameter](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#SetParameter)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Function [AnimationPlayer.Stop](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#Stop)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Event [AnimationPlayer.Ended](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#Ended)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
  * Changed the security of Event [AnimationPlayer.Stopped](https://create.roblox.com/docs/reference/engine/classes/AnimationPlayer#Stopped)
    from: {🔒RobloxScriptSecurity}
    to: {🔒None}
* Update Class [AnimationTrack](https://create.roblox.com/docs/reference/engine/classes/AnimationTrack) [⬆️Extends: Instance] [🧠Memory: Animation] [🏷️ NotCreatable]
  * Added Function [AnimationTrack.GetInternalDebugData](https://create.roblox.com/docs/reference/engine/classes/AnimationTrack#GetInternalDebugData) () -> Dictionary {🚧Animation, InternalTest}
* Update Class [AssetQualityService](https://create.roblox.com/docs/reference/engine/classes/AssetQualityService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [AssetQualityService.CloneAndFixUpForUpload](https://create.roblox.com/docs/reference/engine/classes/AssetQualityService#CloneAndFixUpForUpload) (root: Instance) -> Instance
  * Added Function [AssetQualityService.GetBundleUploadParts](https://create.roblox.com/docs/reference/engine/classes/AssetQualityService#GetBundleUploadParts) (root: Instance, bundleTypeId: int) -> Array
  * Added Function [AssetQualityService.ValidateForUploadAsync](https://create.roblox.com/docs/reference/engine/classes/AssetQualityService#ValidateForUploadAsync) (instances: Array, assetTypeIds: Array, bundleTypeId: int, consumerName: string) -> Dictionary [🏷️ Yields]
* Update Class [AssetService](https://create.roblox.com/docs/reference/engine/classes/AssetService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [AssetService.GetComposedDecalLayers](https://create.roblox.com/docs/reference/engine/classes/AssetService#GetComposedDecalLayers) (decal: Decal) -> Array {🚧PluginOrOpenCloud}
* Update Class [Atmosphere](https://create.roblox.com/docs/reference/engine/classes/Atmosphere) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Property [Atmosphere.StartDistance](https://create.roblox.com/docs/reference/engine/classes/Atmosphere#StartDistance): float [🏷️ NotBrowsable] {🚧Read: Environment | Write: Environment} [⚡ThreadSafety: ReadSafe]
* Update Class [AudioRecorder](https://create.roblox.com/docs/reference/engine/classes/AudioRecorder) [⬆️Extends: Instance] [🧠Memory: Internal] [🏷️ NotBrowsable]
  * Added Property [AudioRecorder.Layout](https://create.roblox.com/docs/reference/engine/classes/AudioRecorder#Layout): AudioChannelLayout {🚧Read: Audio | Write: Audio} [⚡ThreadSafety: ReadSafe]
* Update Class [AvatarAbilityRules](https://create.roblox.com/docs/reference/engine/classes/AvatarAbilityRules) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Property [AvatarAbilityRules.HighFidelityMotionEnabled](https://create.roblox.com/docs/reference/engine/classes/AvatarAbilityRules#HighFidelityMotionEnabled): bool [⚡ThreadSafety: ReadSafe]
* Update Class [AvatarAccessoryRules](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Changed the serialization of Property [AvatarAccessoryRules.BackAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules#BackAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAccessoryRules.FaceAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules#FaceAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAccessoryRules.FrontAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules#FrontAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAccessoryRules.HairAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules#HairAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAccessoryRules.HeadAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules#HeadAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAccessoryRules.NeckAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules#NeckAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAccessoryRules.ShoulderAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules#ShoulderAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAccessoryRules.WaistAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAccessoryRules#WaistAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
* Update Class [AvatarAnimationRules](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Changed the serialization of Property [AvatarAnimationRules.ClimbAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#ClimbAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.FallAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#FallAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.IdleAltAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#IdleAltAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.IdleAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#IdleAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.JumpAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#JumpAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.MoodAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#MoodAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.RunAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#RunAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.SwimAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#SwimAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.SwimIdleAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#SwimIdleAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarAnimationRules.WalkAnimationOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarAnimationRules#WalkAnimationOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
* Update Class [AvatarBodyRules](https://create.roblox.com/docs/reference/engine/classes/AvatarBodyRules) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Changed the serialization of Property [AvatarBodyRules.HeadOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarBodyRules#HeadOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarBodyRules.LeftArmOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarBodyRules#LeftArmOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarBodyRules.LeftLegOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarBodyRules#LeftLegOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarBodyRules.RightArmOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarBodyRules#RightArmOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarBodyRules.RightLegOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarBodyRules#RightLegOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarBodyRules.TorsoOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarBodyRules#TorsoOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
* Update Class [AvatarClothingRules](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Changed the serialization of Property [AvatarClothingRules.ClassicPantsOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#ClassicPantsOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.ClassicShirtOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#ClassicShirtOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.ClassicTShirtOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#ClassicTShirtOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.DressSkirtAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#DressSkirtAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.JacketAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#JacketAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.LeftShoeAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#LeftShoeAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.PantsAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#PantsAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.RightShoeAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#RightShoeAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.ShirtAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#ShirtAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.ShortsAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#ShortsAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.SweaterAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#SweaterAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
  * Changed the serialization of Property [AvatarClothingRules.TShirtAccessoryOverride](https://create.roblox.com/docs/reference/engine/classes/AvatarClothingRules#TShirtAccessoryOverride)
    from: [💾|📁Serialized]
    to: [🚫None]
* Update Class [AvatarCreationService](https://create.roblox.com/docs/reference/engine/classes/AvatarCreationService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [AvatarCreationService.ClearMockSelfieInput](https://create.roblox.com/docs/reference/engine/classes/AvatarCreationService#ClearMockSelfieInput) () -> null {🚧InternalTest}
  * Added Function [AvatarCreationService.SetMockSelfieInput](https://create.roblox.com/docs/reference/engine/classes/AvatarCreationService#SetMockSelfieInput) (mockImage: EditableImage) -> null {🚧InternalTest}
  * Changed the parameters of Function [AvatarCreationService.ValidateUGCAccessoryAsync](https://create.roblox.com/docs/reference/engine/classes/AvatarCreationService#ValidateUGCAccessoryAsync)
    from: (player: Player, accessory: Instance, accessoryType: AccessoryType)
    to: (player: Player = nil, accessory: Instance = nil, accessoryType: AccessoryType = Unknown)
  * Changed the parameters of Function [AvatarCreationService.ValidateUGCBodyPartAsync](https://create.roblox.com/docs/reference/engine/classes/AvatarCreationService#ValidateUGCBodyPartAsync)
    from: (player: Player, instance: Instance, bodyPart: BodyPart)
    to: (player: Player = nil, instance: Instance = nil, bodyPart: BodyPart = Head)
  * Changed the parameters of Function [AvatarCreationService.ValidateUGCFullBodyAsync](https://create.roblox.com/docs/reference/engine/classes/AvatarCreationService#ValidateUGCFullBodyAsync)
    from: (player: Player, humanoidDescription: HumanoidDescription)
    to: (player: Player = nil, humanoidDescription: HumanoidDescription = nil)
* Update Class [StarterGui](https://create.roblox.com/docs/reference/engine/classes/StarterGui) [⬆️Extends: BasePlayerGui] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Property [StarterGui.InteractionMode](https://create.roblox.com/docs/reference/engine/classes/StarterGui#InteractionMode): UIInteractionMode {🚧Read: UI, PluginOrOpenCloud | Write: PluginOrOpenCloud} [⚡ThreadSafety: ReadSafe]
* Added Class [DataModelChangeLogService](https://create.roblox.com/docs/reference/engine/classes/DataModelChangeLogService) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
* Update Class [ExperienceStateRecordingService](https://create.roblox.com/docs/reference/engine/classes/ExperienceStateRecordingService) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Event [ExperienceStateRecordingService.ScreenContextReplaying](https://create.roblox.com/docs/reference/engine/classes/ExperienceStateRecordingService#ScreenContextReplaying)
* Added Class [CustomFaceControls](https://create.roblox.com/docs/reference/engine/classes/CustomFaceControls) {🔒None} [⬆️Extends: FaceControls] [🧠Memory: Animation]
  * Added Property [CustomFaceControls.CustomControlNames](https://create.roblox.com/docs/reference/engine/classes/CustomFaceControls#CustomControlNames) {🚧Read: Animation} [⚡ThreadSafety: ReadSafe]
  * Added Function [CustomFaceControls.GetControl](https://create.roblox.com/docs/reference/engine/classes/CustomFaceControls#GetControl) {🚧Animation}
  * Added Function [CustomFaceControls.GetControlNames](https://create.roblox.com/docs/reference/engine/classes/CustomFaceControls#GetControlNames) {🚧Animation}
  * Added Function [CustomFaceControls.SetControl](https://create.roblox.com/docs/reference/engine/classes/CustomFaceControls#SetControl) {🚧Animation}
* Update Class [InputBinding](https://create.roblox.com/docs/reference/engine/classes/InputBinding) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Function [InputBinding.Recalibrate](https://create.roblox.com/docs/reference/engine/classes/InputBinding#Recalibrate) () -> null {🚧Input}
* Added Class [NavigationGenerator](https://create.roblox.com/docs/reference/engine/classes/NavigationGenerator) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances]
* Added Class [NavigationLink](https://create.roblox.com/docs/reference/engine/classes/NavigationLink) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances]
* Added Class [NavigationModifier](https://create.roblox.com/docs/reference/engine/classes/NavigationModifier) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances]
* Added Class [NavigationService](https://create.roblox.com/docs/reference/engine/classes/NavigationService) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
* Update Class [Workspace](https://create.roblox.com/docs/reference/engine/classes/Workspace) [⬆️Extends: WorldRoot] [🧠Memory: BaseParts] [🏷️ NotCreatable] [🏷️ Service]
  * Removed Property Workspace.ReplicateInstanceDestroySetting
* Update Class [ParticleEmitter](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Property [ParticleEmitter.AlphaErosion](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#AlphaErosion): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.BaseWarpStrength](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#BaseWarpStrength): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailContent](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailContent): Content {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailEnabled](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailEnabled): bool {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailRotSpeed](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailRotSpeed): NumberRange {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailRotation](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailRotation): NumberRange {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailScrollSpeedX](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailScrollSpeedX): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailScrollSpeedY](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailScrollSpeedY): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailSize](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailSize): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailSquash](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailSquash): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.DetailWarpStrength](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#DetailWarpStrength): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.WarpContent](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#WarpContent): Content {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.WarpEnabled](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#WarpEnabled): bool {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.WarpRotSpeed](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#WarpRotSpeed): NumberRange {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.WarpRotation](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#WarpRotation): NumberRange {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.WarpScrollSpeedX](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#WarpScrollSpeedX): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.WarpScrollSpeedY](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#WarpScrollSpeedY): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.WarpSize](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#WarpSize): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter.WarpSquash](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter#WarpSquash): NumberSequence {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
* Update Class [ParticleEmitter2D](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotBrowsable]
  * Added Property [ParticleEmitter2D.AlphaErosion](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#AlphaErosion): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.BaseWarpStrength](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#BaseWarpStrength): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailContent](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailContent): Content [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailEnabled](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailEnabled): bool [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailRotSpeed](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailRotSpeed): NumberRange [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailRotation](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailRotation): NumberRange [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailScrollSpeedX](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailScrollSpeedX): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailScrollSpeedY](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailScrollSpeedY): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailSize](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailSize): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailSquash](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailSquash): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.DetailWarpStrength](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#DetailWarpStrength): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.WarpContent](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#WarpContent): Content [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.WarpEnabled](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#WarpEnabled): bool [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.WarpRotSpeed](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#WarpRotSpeed): NumberRange [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.WarpRotation](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#WarpRotation): NumberRange [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.WarpScrollSpeedX](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#WarpScrollSpeedX): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.WarpScrollSpeedY](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#WarpScrollSpeedY): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.WarpSize](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#WarpSize): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
  * Added Property [ParticleEmitter2D.WarpSquash](https://create.roblox.com/docs/reference/engine/classes/ParticleEmitter2D#WarpSquash): NumberSequence [🏷️ NotBrowsable] {🚧Read: Basic | Write: Basic} [⚡ThreadSafety: ReadSafe]
* Added Class [QueueMessage](https://create.roblox.com/docs/reference/engine/classes/QueueMessage) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ NotReplicated]
  * Added Property [QueueMessage.Id](https://create.roblox.com/docs/reference/engine/classes/QueueMessage#Id) [🏷️ ReadOnly] [🏷️ NotReplicated] {🚧Read: DataStore | Write: DataStore} [⚡ThreadSafety: ReadSafe]
  * Added Property [QueueMessage.Key](https://create.roblox.com/docs/reference/engine/classes/QueueMessage#Key) [🏷️ ReadOnly] [🏷️ NotReplicated] {🚧Read: DataStore | Write: DataStore} [⚡ThreadSafety: ReadSafe]
  * Added Property [QueueMessage.PublishedAt](https://create.roblox.com/docs/reference/engine/classes/QueueMessage#PublishedAt) [🏷️ ReadOnly] [🏷️ NotReplicated] {🚧Read: DataStore | Write: DataStore} [⚡ThreadSafety: ReadSafe]
  * Added Function [QueueMessage.GetValue](https://create.roblox.com/docs/reference/engine/classes/QueueMessage#GetValue) {🚧DataStore}
* Added Class [ScriptDiagnosticsService](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService) {🔒None} [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service] [🏷️ NotReplicated]
  * Added Function [ScriptDiagnosticsService.GetActiveDocumentUri](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService#GetActiveDocumentUri)
  * Added Function [ScriptDiagnosticsService.GetDiagnostics](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService#GetDiagnostics)
  * Added Function [ScriptDiagnosticsService.OpenDiagnostic](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService#OpenDiagnostic)
  * Added Function [ScriptDiagnosticsService.OpenDiagnosticDocumentation](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService#OpenDiagnosticDocumentation)
  * Added Event [ScriptDiagnosticsService.ActiveDocumentChanged](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService#ActiveDocumentChanged)
  * Added Event [ScriptDiagnosticsService.DiagnosticsChanged](https://create.roblox.com/docs/reference/engine/classes/ScriptDiagnosticsService#DiagnosticsChanged)
* Update Class [GlobalSettings](https://create.roblox.com/docs/reference/engine/classes/GlobalSettings) [⬆️Extends: GenericSettings] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ NotBrowsable]
  * Changed the parameters of Function [GlobalSettings.SetFFlagOverrides](https://create.roblox.com/docs/reference/engine/classes/GlobalSettings#SetFFlagOverrides)
    from: (overrides: string)
    to: (overrides: string, applyFlagsDangerous: bool = false)
* Update Class [StandardQueue](https://create.roblox.com/docs/reference/engine/classes/StandardQueue) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ NotReplicated]
  * Changed the parameters of Function [StandardQueue.PublishAsync](https://create.roblox.com/docs/reference/engine/classes/StandardQueue#PublishAsync)
    from: (data: Variant, messageKey: string = )
    to: (messageValue: Variant, messageKey: string = )
* Update Class [StarterPlayer](https://create.roblox.com/docs/reference/engine/classes/StarterPlayer) [⬆️Extends: Instance] [🧠Memory: Instances] [🏷️ NotCreatable] [🏷️ Service]
  * Added Function [StarterPlayer.GetLoadCharacterLayeredClothing](https://create.roblox.com/docs/reference/engine/classes/StarterPlayer#GetLoadCharacterLayeredClothing) () -> LoadCharacterLayeredClothing {🚧Players, PluginOrOpenCloud}
  * Added Function [StarterPlayer.SetLoadCharacterLayeredClothing](https://create.roblox.com/docs/reference/engine/classes/StarterPlayer#SetLoadCharacterLayeredClothing) (mode: LoadCharacterLayeredClothing) -> null {🚧Players, PluginOrOpenCloud}
* Update Class [TextChatCommand](https://create.roblox.com/docs/reference/engine/classes/TextChatCommand) [⬆️Extends: Instance] [🧠Memory: Instances]
  * Added Property [TextChatCommand.DeliverMessage](https://create.roblox.com/docs/reference/engine/classes/TextChatCommand#DeliverMessage): bool {🚧Read: Chat} [⚡ThreadSafety: ReadSafe]
  * Added Property [TextChatCommand.MatchMode](https://create.roblox.com/docs/reference/engine/classes/TextChatCommand#MatchMode): TextChatCommandMatchMode {🚧Read: Chat} [⚡ThreadSafety: ReadSafe]
* Update Enum [DomainType](https://create.roblox.com/docs/reference/engine/enums/DomainType)
  * Added EnumItem `Global` (4)
* Update Enum [InputActionType](https://create.roblox.com/docs/reference/engine/enums/InputActionType)
  * Added EnumItem `CFrame` (5)
* Update Enum [InternalVideoUsage](https://create.roblox.com/docs/reference/engine/enums/InternalVideoUsage)
  * Added EnumItem `InterstitialAd` (4)
* Update Enum [KeyCode](https://create.roblox.com/docs/reference/engine/enums/KeyCode)
  * Added EnumItem `RotationRate` (1061)
  * Added EnumItem `PitchRate` (1062)
  * Added EnumItem `YawRate` (1063)
  * Added EnumItem `RollRate` (1064)
  * Added EnumItem `LinearAcceleration` (1070)
  * Added EnumItem `Gravity` (1075)
  * Added EnumItem `PitchTilt` (1080)
  * Added EnumItem `RollTilt` (1081)
  * Added EnumItem `SpatialOrientation` (1082)
* Update Enum [ModerationResultLabel](https://create.roblox.com/docs/reference/engine/enums/ModerationResultLabel)
  * Added EnumItem `HighSeverity` (10)
  * Added EnumItem `Bullying` (11)
  * Added EnumItem `Discrimination` (12)
  * Added EnumItem `Violence` (13)
  * Added EnumItem `RomanticOrSexual` (14)
  * Removed EnumItem `ChildExploitation`
  * Removed EnumItem `SuicideSelfInjuryAndHarmfulBehavior`
  * Removed EnumItem `ThreatsBullyingAndHarassment`
  * Removed EnumItem `TerrorismAndViolentExtremism`
  * Removed EnumItem `DiscriminationSlursAndHateSpeech`
  * Removed EnumItem `RealWorldSensitiveEvents`
  * Removed EnumItem `ViolentContentAndGore`
  * Removed EnumItem `RomanticAndSexualContent`
  * Removed EnumItem `IllegalAndRegulatedGoodsAndActivities`
* Added Enum [TextChatCommandMatchMode](https://create.roblox.com/docs/reference/engine/enums/TextChatCommandMatchMode)
  * Added EnumItem `StartsWith` (0)
  * Added EnumItem `Exact` (1)
  * Added EnumItem `WholeWord` (2)
* Added Enum [UIInteractionMode](https://create.roblox.com/docs/reference/engine/enums/UIInteractionMode)
  * Added EnumItem `AllowUserChoice` (0)
  * Added EnumItem `FocusSelection` (1)
  * Added EnumItem `VirtualCursor` (2)
* Added Enum [WindowFullscreenMethod](https://create.roblox.com/docs/reference/engine/enums/WindowFullscreenMethod)
  * Added EnumItem `OsWindowControl` (0)
  * Added EnumItem `KeyboardShortcut` (1)
  * Added EnumItem `InGameMenu` (2)
  * Added EnumItem `TitleBar` (3)
  * Added EnumItem `Programmatic` (4)
