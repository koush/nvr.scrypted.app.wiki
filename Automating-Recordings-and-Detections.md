This is a script that creates a switch that can toggle either the NVR recording or detections (modify as necessary).

```ts
// Add your cameras by name here. These are examples.
const cameras = [
    'Kitchen',
    'Front Door',
];

const nvr = systemManager.getDeviceById('@scrypted/nvr');
const nvrDetection = systemManager.getDeviceById('@scrypted/nvr', 'detection');

// CHANGE THIS TO "nvr" to toggle recording.
// CHANGE THIS TO "nvrDetection" to toggle detection.
const thingToToggle = nvrDetection;

function getCameras() {
    const devices: ScryptedDevice[] = [];
    for (const camera of cameras) {
        const d = systemManager.getDeviceByName(camera);
        if (!d)
            log.a(`${camera} not found.`);
        else
            devices.push(d);
    }
    return devices;
}

class NvrToggle extends ScryptedDeviceBase implements OnOff {
    constructor(nativeId: string) {
        super(nativeId);
        systemManager.getDeviceById(this.id).setType(ScryptedDeviceType.Switch);
    }
    async turnOn(): Promise<void> {
        this.on = false;
        for (const camera of getCameras()) {
            camera.setMixins([...camera.mixins || [], thingToToggle.id]);
        }
    }
    async turnOff(): Promise<void> {
        this.on = true;
        for (const camera of getCameras()) {
            camera.setMixins((camera.mixins || []).filter(id => id !== thingToToggle.id));
        }
    }
}

export default NvrToggle;
```