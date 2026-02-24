# ADVANCED-HLSL-SHADER
HLSL
//==============================================================
// ADVANCED HLSL SHADER
// Includes:
// - Phong Lighting
// - Normal Mapping
// - Specular Mapping
// - Multiple Lights
// - Fog
// - Texture Blending
// - Time Animation
//==============================================================

//--------------------------------------------------------------
// CONSTANT BUFFERS
//--------------------------------------------------------------

cbuffer MatrixBuffer : register(b0)
{
    matrix worldMatrix;
    matrix viewMatrix;
    matrix projectionMatrix;
};

cbuffer CameraBuffer : register(b1)
{
    float3 cameraPosition;
    float padding;
};

cbuffer LightBuffer : register(b2)
{
    float4 ambientColor;
    float4 diffuseColor;
    float4 specularColor;

    float3 lightDirection;
    float specularPower;

    float3 pointLightPosition;
    float pointLightRange;
};

cbuffer TimeBuffer : register(b3)
{
    float time;
    float3 padding2;
};

//--------------------------------------------------------------
// TEXTURES & SAMPLERS
//--------------------------------------------------------------

Texture2D shaderTexture     : register(t0);
Texture2D normalMap         : register(t1);
Texture2D specularMap       : register(t2);
Texture2D blendTexture      : register(t3);

SamplerState SampleType     : register(s0);

//--------------------------------------------------------------
// INPUT STRUCTURES
//--------------------------------------------------------------

struct VS_INPUT
{
    float3 position : POSITION;
    float2 tex      : TEXCOORD0;
    float3 normal   : NORMAL;
    float3 tangent  : TANGENT;
};

struct PS_INPUT
{
    float4 position  : SV_POSITION;
    float2 tex       : TEXCOORD0;
    float3 normal    : TEXCOORD1;
    float3 worldPos  : TEXCOORD2;
    float3 tangent   : TEXCOORD3;
};

//--------------------------------------------------------------
// VERTEX SHADER
//--------------------------------------------------------------

PS_INPUT VS_Main(VS_INPUT input)
{
    PS_INPUT output;

    float4 worldPos = mul(float4(input.position, 1.0f), worldMatrix);
    worldPos = mul(worldPos, viewMatrix);
    worldPos = mul(worldPos, projectionMatrix);

    output.position = worldPos;
    output.tex = input.tex;

    output.normal = mul(input.normal, (float3x3)worldMatrix);
    output.tangent = mul(input.tangent, (float3x3)worldMatrix);
    output.worldPos = mul(float4(input.position,1.0f), worldMatrix).xyz;

    return output;
}

//--------------------------------------------------------------
// PHONG LIGHTING FUNCTION
//--------------------------------------------------------------

float4 CalculateLighting(
    float3 normal,
    float3 viewDir,
    float3 lightDir,
    float4 textureColor,
    float specIntensity)
{
    float NdotL = saturate(dot(normal, -lightDir));

    float4 diffuse = diffuseColor * NdotL;

    float3 reflection = reflect(lightDir, normal);
    float spec = pow(saturate(dot(reflection, viewDir)), specularPower);
    float4 specular = specularColor * spec * specIntensity;

    return (ambientColor + diffuse) * textureColor + specular;
}

//--------------------------------------------------------------
// PIXEL SHADER
//--------------------------------------------------------------

float4 PS_Main(PS_INPUT input) : SV_TARGET
{
    // Normalize vectors
    float3 normal = normalize(input.normal);
    float3 tangent = normalize(input.tangent);
    float3 viewDir = normalize(cameraPosition - input.worldPos);

    //----------------------------------------------------------
    // NORMAL MAPPING
    //----------------------------------------------------------

    float3 bitangent = cross(normal, tangent);

    float3x3 TBN = float3x3(tangent, bitangent, normal);

    float3 normalMapSample = normalMap.Sample(SampleType, input.tex).rgb;
    normalMapSample = normalMapSample * 2.0f - 1.0f;

    normal = normalize(mul(normalMapSample, TBN));

    //----------------------------------------------------------
    // TEXTURE SAMPLING
    //----------------------------------------------------------

    float2 animatedTex = input.tex + float2(time * 0.05f, 0);

    float4 baseTexture = shaderTexture.Sample(SampleType, animatedTex);
    float4 blendTex = blendTexture.Sample(SampleType, input.tex);

    float4 finalTexture = lerp(baseTexture, blendTex, 0.5f);

    //----------------------------------------------------------
    // SPECULAR MAP
    //----------------------------------------------------------

    float specIntensity = specularMap.Sample(SampleType, input.tex).r;

    //----------------------------------------------------------
    // DIRECTIONAL LIGHT
    //----------------------------------------------------------

    float4 dirLightColor = CalculateLighting(
        normal,
        viewDir,
        lightDirection,
        finalTexture,
        specIntensity);

    //----------------------------------------------------------
    // POINT LIGHT
    //----------------------------------------------------------

    float3 toPointLight = pointLightPosition - input.worldPos;
    float distance = length(toPointLight);
    float attenuation = saturate(1.0f - (distance / pointLightRange));

    float3 pointLightDir = normalize(toPointLight);

    float4 pointLightColor = CalculateLighting(
        normal,
        viewDir,
        -pointLightDir,
        finalTexture,
        specIntensity) * attenuation;

    //----------------------------------------------------------
    // FOG EFFECT
    //----------------------------------------------------------

    float fogStart = 10.0f;
    float fogEnd = 50.0f;

    float fogFactor = saturate((fogEnd - distance) / (fogEnd - fogStart));
    float4 fogColor = float4(0.5f, 0.6f, 0.7f, 1.0f);

    float4 finalColor = dirLightColor + pointLightColor;

    finalColor = lerp(fogColor, finalColor, fogFactor);

    return finalColor;
}

//--------------------------------------------------------------
// TECHNIQUE (for FX framework if used)
//--------------------------------------------------------------

technique11 AdvancedTechnique
{
    pass P0
    {
        SetVertexShader( CompileShader( vs_5_0, VS_Main() ) );
        SetPixelShader( CompileShader( ps_5_0, PS_Main() ) );
    }
}
# OUTPUT
https://i.supaimg.com/b07f367b-02ce-46e8-be00-5734adffe9c9/f869ab07-710b-4a51-9098-18303bb1a5c3.png
