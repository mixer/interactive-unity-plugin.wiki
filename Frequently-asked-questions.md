**Q**: Can I restyle the BeamDialog prefab?   
**A**: Absolutely. The BeamDialog component is included for your convenience, but you are free to restyle it to match your game’s aesthetic or even build your own. The user just needs a way to enter the code in the Beam website for authentication so you are free to show that in any way that makes sense.

**Q**: What is the difference between the Beam.* APIs and the BeamManager.* APIs?   
**A**: The Beam.* APIs are just a thin wrapper around the BeamManager.* APIs that them easier to use in Unity. For instance, they automatically calling the BeamManager.SingletonInstance.DoWork() method in update and raise events on the game thread so you can handle them without getting a wrong thread exception. They also include conditional checks so they won’t cause build errors on platforms that the Beam SDK does not support yet.

