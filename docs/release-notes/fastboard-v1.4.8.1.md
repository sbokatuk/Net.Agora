# Net.Agora.Fastboard 1.4.8.1

`Net.Agora.Fastboard` and `Net.Agora.Fastboard.Maui` wrap Fastboard Android 1.8.4.1 and iOS 1.4.8.1. Set `AgoraFastboardOptions.Region` to `"eu"` to join rooms in Frankfurt. Existing London rooms continue to use `"gb-lon"`.

The Android room listener implements the three upload queue callbacks introduced in Fastboard 1.8.4, including the pressure callback used when leaving a room.
