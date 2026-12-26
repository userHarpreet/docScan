<script lang="ts">
    import { NativeViewElementNode } from '@nativescript-community/svelte-native/dom';
    import { Label } from '@nativescript/core';
    import { closeModal } from '@shared/utils/svelte/ui';
    import { QuadPoint } from 'plugin-nativeprocessor';
    import CropView from '~/components/common/CropView.svelte';
    import { lc } from '~/helpers/locale';
    import { isEInk } from '~/helpers/theme';
    import { ImportImageData } from '~/models/OCRDocument';
    import { appIcon } from '~/utils/appIcons';
    import { hapticImpact } from '~/utils/haptics';
    import { colors, isLandscape, windowInset } from '~/variables';
    let { colorOnPrimary, colorOnPrimaryContainer, colorPrimary, colorPrimaryContainer } = $colors;
    // technique for only specific properties to get updated on store change
    $: ({ colorOnPrimary, colorOnPrimaryContainer, colorPrimary, colorPrimaryContainer } = $colors);

    let hint: NativeViewElementNode<Label>;
    let cropView: CropView;

    // the editor is dark in every theme
    const screenColor = isEInk ? '#FFFFFF' : '#0E0E10';
    const textColor = isEInk ? '#000000' : __IOS__ ? '#FFFFFF' : '#E2E2E9';
    const hintColor = isEInk ? '#000000B3' : '#FFFFFFB3';

    export let cropItem: ImportImageData;
    export let quad;
    export let quadChanged = false;
    let quads;
    $: quads = quad ? [quad] : [];

    function onRecropTapFinish() {
        closeModal(quadChanged ? quads[0] : undefined);
    }
    function onClose() {
        closeModal();
    }

    function getFullQuad(): QuadPoint[] {
        const shouldInverse = cropItem.imageRotation % 180 !== 0;
        const imageWidth = shouldInverse ? cropItem.imageHeight : cropItem.imageWidth;
        const imageHeight = shouldInverse ? cropItem.imageWidth : cropItem.imageHeight;
        return [
            [0, 0],
            [imageWidth, 0],
            [imageWidth, imageHeight],
            [0, imageHeight]
        ];
    }
    function isFullQuad(current: QuadPoint[]) {
        const full = getFullQuad();
        return !!current && current.every((point, index) => point[0] === full[index][0] && point[1] === full[index][1]);
    }
    let isFullImage = false;
    $: isFullImage = !!cropItem && isFullQuad(quads[0]);

    function resetCrop() {
        if (!isFullImage) {
            hapticImpact();
            cropView?.applyQuad(getFullQuad());
        }
    }
    function onUndo() {
        cropView?.applyUndo();
    }
    function onRedo() {
        cropView?.applyRedo();
    }
    function onUndosChanged() {
        //trigger update
        cropItem = cropItem;
    }
    // the hint leaves while a handle is dragged, the row stays reserved
    function onDragging({ detail: dragging }: CustomEvent<boolean>) {
        if (!isEInk) {
            hint?.nativeView?.animate({ opacity: dragging ? 0 : 1, duration: dragging ? 100 : 150 });
        }
    }

    // iOS: the tools at the left, the main action at the right. Android: a dark floating toolbar with the tools, the main action is in the top bar
    // landscape: the tools are in the bar, the room of the toolbar and of the hint goes to the image
    $: bottomItems = getBottomItems($isLandscape, isFullImage);
    function getBottomItems(landscape: boolean, fullImage: boolean) {
        if (landscape || __ANDROID__) {
            return [];
        }
        return [{ text: lc('full_image'), enabled: !fullImage, onTap: resetCrop }, { spacer: true }, { text: lc('save'), prominent: true, color: colorPrimary, onTap: onRecropTapFinish }];
    }
</script>

<frame id="cropFrame">
    <appPage id="cropEdit" backgroundColor={screenColor} statusBarStyle={isEInk ? 'light' : 'dark'}>
        <appBar
            {bottomItems}
            android:backgroundColor={screenColor}
            android:bottomBarBackgroundColor="#2B2D33"
            android:bottomBarColor={textColor}
            color={textColor}
            iosIconRenderingMode="alwaysTemplate"
            size="small"
            subtitle={$isLandscape ? lc('crop_edit_doc') : undefined}
            title={__ANDROID__ || $isLandscape ? lc('crop') : ''}>
            {#if __ANDROID__}
                <navigationButton {...{ 'android.systemIcon': 'ic_menu_close_clear_cancel' }} on:tap={onClose} />
            {:else}
                <appBarItem icon={appIcon('close')} text={lc('close')} on:tap={onClose} />
            {/if}
            {#if __IOS__ || $isLandscape}
                <appBarItem {...{ isEnabled: cropItem?.undos.length > 0 }} icon={appIcon('undo')} ios.position="right" text={lc('undo')} on:tap={onUndo} />
                <appBarItem {...{ isEnabled: cropItem?.redos.length > 0 }} icon={appIcon('redo')} ios.position="right" text={lc('redo')} on:tap={onRedo} />
            {/if}
            {#if $isLandscape}
                <appBarItem {...{ isEnabled: !isFullImage }} icon={appIcon('full_image')} ios.position="right" text={lc('full_image')} on:tap={resetCrop} />
            {/if}
            {#if __ANDROID__ || $isLandscape}
                <appBarItem ios.position="right" prominent={true} text={lc('save')} on:tap={onRecropTapFinish} />
            {/if}
        </appBar>
        <gridlayout class="pageContent" backgroundColor={screenColor} paddingTop={8} rows="*,auto,auto" android:paddingBottom={$windowInset.bottom}>
            <CropView bind:this={cropView} {...cropItem ? cropItem : null} {quads} bind:quadChanged on:dragging={onDragging} on:undosChanged={onUndosChanged} />
            <label
                bind:this={hint}
                color={hintColor}
                fontSize={16}
                fontWeight="600"
                height={44}
                marginBottom={__IOS__ ? 8 : 0}
                marginTop={8}
                row={1}
                text={lc('crop_edit_doc')}
                textAlignment="center"
                textWrap={true}
                verticalTextAlignment="center"
                visibility={$isLandscape ? 'collapsed' : 'visible'} />
            {#if __ANDROID__ && !$isLandscape}
                <gridlayout columns="*,8,*,8,*,8,*" padding="8 12 12 12" row={2}>
                    <stacklayout
                        backgroundColor={colorPrimaryContainer}
                        borderRadius={18}
                        col={0}
                        height={68}
                        isEnabled={cropItem?.undos.length > 0}
                        opacity={cropItem?.undos.length > 0 ? 1 : 0.4}
                        padding="8 4"
                        verticalAlignment="center"
                        on:tap={onUndo}>
                        <label class="mdi" color={colorOnPrimaryContainer} fontSize={30} horizontalAlignment="center" text="mdi-undo" />
                        <label color={colorOnPrimaryContainer} fontSize={13} fontWeight="bold" horizontalAlignment="center" marginTop={2} text={lc('undo')} />
                    </stacklayout>
                    <stacklayout
                        backgroundColor={colorPrimaryContainer}
                        borderRadius={18}
                        col={2}
                        height={68}
                        isEnabled={cropItem?.redos.length > 0}
                        opacity={cropItem?.redos.length > 0 ? 1 : 0.4}
                        padding="8 4"
                        verticalAlignment="center"
                        on:tap={onRedo}>
                        <label class="mdi" color={colorOnPrimaryContainer} fontSize={30} horizontalAlignment="center" text="mdi-redo" />
                        <label color={colorOnPrimaryContainer} fontSize={13} fontWeight="bold" horizontalAlignment="center" marginTop={2} text={lc('redo')} />
                    </stacklayout>
                    <stacklayout
                        backgroundColor={colorPrimaryContainer}
                        borderRadius={18}
                        col={4}
                        height={68}
                        isEnabled={!isFullImage}
                        opacity={!isFullImage ? 1 : 0.4}
                        padding="8 4"
                        verticalAlignment="center"
                        on:tap={resetCrop}>
                        <label class="mdi" color={colorOnPrimaryContainer} fontSize={30} horizontalAlignment="center" text="mdi-crop-free" />
                        <label color={colorOnPrimaryContainer} fontSize={13} fontWeight="bold" horizontalAlignment="center" marginTop={2} text={lc('full_image')} />
                    </stacklayout>
                    <stacklayout
                        backgroundColor={colorPrimary}
                        borderRadius={18}
                        col={6}
                        height={68}
                        padding="8 4"
                        verticalAlignment="center"
                        on:tap={onRecropTapFinish}>
                        <label class="mdi" color={colorOnPrimary} fontSize={30} horizontalAlignment="center" text="mdi-check" />
                        <label color={colorOnPrimary} fontSize={13} fontWeight="bold" horizontalAlignment="center" marginTop={2} text={lc('save')} />
                    </stacklayout>
                </gridlayout>
            {/if}
        </gridlayout>
    </appPage>
</frame>
