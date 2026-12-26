<script lang="ts">
    import { pickFolder } from '@nativescript-community/ui-document-picker';
    import { closeBottomSheet } from '@nativescript-community/ui-bottomsheet/svelte';
    import SettingsSlider from '@shared/components/SettingsSlider.svelte';
    import { showError } from '@shared/utils/showError';
    import FormTextField from '~/components/common/FormTextField.svelte';
    import { lc } from '~/helpers/locale';
    import { getDirectoryName } from '~/utils/ui';
    import { colors } from '~/variables';

    let { colorOnPrimary, colorOnSurface, colorOnSurfaceVariant, colorOutline, colorPrimary, colorSurfaceContainer, colorSurfaceVariant } = $colors;
    $: ({ colorOnPrimary, colorOnSurface, colorOnSurfaceVariant, colorOutline, colorPrimary, colorSurfaceContainer, colorSurfaceVariant } = $colors);

    export let jpegQuality: number;
    export let folder: string;
    export let password: string = null;
    export let filename: string = null;
    export let showFilename = true;

    async function selectFolder() {
        try {
            const result = await pickFolder({ multipleSelection: false, permissions: { write: true, persistable: true, read: true } });
            if (result.folders?.length) {
                folder = result.folders[0];
            }
        } catch (error) {
            showError(error);
        }
    }
    function onPasswordChange(event: { value: string }) {
        password = event.value?.length ? event.value : null;
    }
    function done() {
        if (!showFilename || filename?.length > 0) {
            closeBottomSheet({ filename, folder, jpegQuality, password });
        }
    }
</script>

<gesturerootview rows="auto,auto">
    <gridlayout columns="auto,*" padding="18 20 10 20">
        <label class="mdi" color={colorPrimary} fontSize={28} text="mdi-file-document-outline" verticalAlignment="center" />
        <label col={1} color={colorOnSurface} fontSize={22} fontWeight="bold" marginLeft={10} text={lc('export_settings')} verticalAlignment="center" />
    </gridlayout>
    <stacklayout padding="4 20 24 20" row={1}>
        <gridlayout
            backgroundColor={colorSurfaceContainer}
            borderColor={colorOutline}
            borderRadius={18}
            borderWidth={1}
            columns="*,auto"
            marginBottom={12}
            minHeight={72}
            padding="12 16"
            on:tap={selectFolder}>
            <stacklayout verticalAlignment="center">
                <label color={colorOnSurfaceVariant} fontSize={15} fontWeight="600" text={lc('folder')} />
                <label color={colorOnSurface} fontSize={18} fontWeight="bold" lineBreak="middle" maxLines={1} marginTop={2} text={folder ? getDirectoryName(folder) : lc('please_choose_export_folder')} />
            </stacklayout>
            <label class="mdi" col={1} color={colorPrimary} fontSize={30} marginLeft={10} text="mdi-folder-outline" verticalAlignment="center" />
        </gridlayout>

        {#if showFilename}
            <FormTextField autocapitalizationType="none" autocorrect={false} fontSize={18} label={lc('filename')} returnKeyType="next" bind:text={filename} />
        {/if}

        <SettingsSlider margin="10 4" max={100} min={0} onChange={(value) => (jpegQuality = value)} step={1} title={lc('jpeg_quality')} value={jpegQuality} />

        <FormTextField autocapitalizationType="none" autocorrect={false} fontSize={18} label={lc('optional_pdf_password')} onChange={onPasswordChange} returnKeyType="done" secure={true} text={password} />

        <gridlayout columns="*,12,*" marginTop={18}>
            <gridlayout backgroundColor={colorSurfaceVariant} borderRadius={20} col={0} height={58} on:tap={() => closeBottomSheet(undefined)}>
                <gridlayout columns="auto,auto" horizontalAlignment="center" verticalAlignment="center">
                    <label class="mdi" color={colorOnSurface} fontSize={26} text="mdi-close" verticalAlignment="center" />
                    <label col={1} color={colorOnSurface} fontSize={18} fontWeight="bold" marginLeft={8} text={lc('cancel')} verticalAlignment="center" />
                </gridlayout>
            </gridlayout>
            <gridlayout
                backgroundColor={colorPrimary}
                borderRadius={20}
                col={2}
                height={58}
                opacity={!showFilename || filename?.length > 0 ? 1 : 0.45}
                on:tap={done}>
                <gridlayout columns="auto,auto" horizontalAlignment="center" verticalAlignment="center">
                    <label class="mdi" color={colorOnPrimary} fontSize={26} text="mdi-check" verticalAlignment="center" />
                    <label col={1} color={colorOnPrimary} fontSize={18} fontWeight="bold" marginLeft={8} text={lc('save')} verticalAlignment="center" />
                </gridlayout>
            </gridlayout>
        </gridlayout>
    </stacklayout>
</gesturerootview>
