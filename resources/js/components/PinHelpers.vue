<script>
export default {

    methods: {
        
        pinsMetaPath() {
            const mpp = this.bard.metaPathPrefix;
            const handle = this.bard.handle;
            const prefix = mpp ? `${mpp}.${handle}` : handle;
            return `${prefix}.btsPins.existing`;
        },

        updatePinMeta(id, meta) {
            this.bard.publishContainer.setFieldMeta(this.pinsMetaPath(), {
                ...this.bard.meta.btsPins.existing,
                [id]: clone(meta),
            });
        },
        
        pastePin(attrs) {
            const old_id = attrs.id;
            const id = uniqid();
            const values = attrs.values;
            const meta = this.bard.meta.btsPins?.existing[old_id] || this.bard.meta.btsPins?.new[values.type] || {};

            this.updatePinMeta(id, meta);

            return { id, values };
        },

    },

}
</script>
